# Binance Virtual Trader Tool

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js Version](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen)](https://nodejs.org/)
[![Next.js](https://img.shields.io/badge/Next.js-14-black)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-blue)](https://www.typescriptlang.org/)

A local paper-trading simulator for Binance USDⓈ-M Futures. It uses live Binance mark prices, closes positions automatically at stop-loss and take-profit, and keeps a full history in SQLite.

- It does **not** place real orders.
- It does **not** need API keys: only public Binance endpoints are used.
- It **does** stream live Binance Futures mark prices and recalculates PnL on every tick.

Use it to test strategy ideas and trading signals against a measurable track record before risking real money.

📖 **Read more**: [Building a Smart Crypto Trading Assistant & Virtual Trading Platform](https://missing-title.com/blog/building-smart-crypto-trading-assistant-virtual-trading-platform#paper-trading)

---

## 📸 Screenshots

### Trading dashboard
Position form on the left, and open positions with live mark price and unrealized PnL on the right.

![Trading dashboard](docs/screenshots/trading.png)

### Trading history
Closed positions grouped by day, with an overall and a per-day summary.

![Trading history](docs/screenshots/history.png)

### Event log
Audit trail of position creation, SL/TP triggers and manual closes.

![Event log](docs/screenshots/events.png)

### Settings

![Settings](docs/screenshots/settings.png)

> The screenshots show demo trades that were opened on live Binance prices. The SL and TP were set very tight on purpose, so the trigger engine would close them within minutes.

---

## How it works

1. **Create a virtual position.** Choose LONG or SHORT, a size (in USDT or in coin quantity), leverage, an entry type, and optional SL/TP. The position is saved to SQLite at once.
2. **Stream mark prices from Binance.** A WebSocket client subscribes to `<symbol>@markPrice` on Binance Futures for every symbol that has an open position. Binance sends a new mark price **about every 3 seconds**.
3. **Run SL/TP automatically.** On every price tick, the trigger engine checks each open position of that symbol. When SL or TP is hit, the position is closed at the current mark price, and a fill and an event are written.
4. **Push live updates to the UI.** The UI does not poll. It listens to a Server-Sent Events stream (`/api/paper/stream`) that sends the initial state, position updates, trigger notifications and a heartbeat every 30 seconds.
5. **Keep an audit trail.** Positions, fills, events and settings are stored locally, so you can see both whether a trade won and what happened, and why.

## What you can do with it

- Open positions and watch PnL update live
- Let SL/TP close positions automatically
- Close positions manually
- Delete positions (open or closed) from the database
- Review closed trades grouped by day, and the event log
- Export closed trades to CSV *(currently broken, see [Known issues](#-known-issues))*
- Restart the app without losing state (SQLite persistence)

## 📋 Prerequisites

- **Node.js** 18.0.0 or higher
- **npm**
- An internet connection with access to `fapi.binance.com` and `fstream.binance.com`. Binance Futures is not available in some regions.

## 🛠️ Installation

```bash
git clone https://github.com/ArialBlack/binance-virtual-trader-tool.git
cd binance-virtual-trader-tool
npm install
```

You can also copy the environment template. All variables are optional, and the defaults work without it:

```bash
cp .env.local.example .env.local
```

| Variable | Default | Description |
|----------|---------|-------------|
| `DATABASE_PATH` | `./database/paper-trading.db` | SQLite file. Its directory must already exist, unless you keep the default. |
| `LOG_LEVEL` | `info` | One of `debug`, `info`, `warn`, `error`, `fatal`. |
| `BINANCE_WS_URL` | `wss://fstream.binance.com/market/ws` | Binance Futures market-stream WebSocket. |

> ⚠️ Binance moved its USDⓈ-M market streams to `/market/ws`. The old `wss://fstream.binance.com/ws` endpoint still accepts subscriptions, but it no longer sends mark-price updates. If prices never appear in the table, check this variable first.

The database and its tables are created automatically on first run.

## 🏃 Running

### Development

```bash
npm run dev
```

Open <http://localhost:3000/paper>.

### Production

```bash
npm run build
npm start
```

## 📚 Usage guide

### Creating a position

On <http://localhost:3000/paper>, fill in the form:

| Field | Notes |
|-------|-------|
| **Symbol** | A USDT-margined perpetual, such as `BTCUSDT` or `ETHUSDT`. |
| **Side** | LONG or SHORT. |
| **Size mode / Size** | `USDT` is the **notional** position value, not the margin. `QTY` is the number of coins. |
| **Leverage** | 1–125. It is saved with the position and shown, but it does **not** change quantity, PnL or PnL %. There is no margin or liquidation model. |
| **Entry type** | `Market` opens at the current Binance price. `Limit` opens **immediately at the price you enter**: there is no pending order that waits to be filled. |
| **Stop loss / Take profit** | Optional. Enter them either as a **%** of the entry price or as an absolute **price**. A % value is converted to a price when the position is created. The SL and TP default to the values set on the Settings page. |
| **Notes** | Free text, shown in the tables and the CSV. |

### Monitoring positions

- The table shows all open positions. Mark price, PnL and PnL % update with every Binance tick (about every 3 s).
- The SL and TP columns show the price and its distance from the entry, in %.
- **Close** closes the position at the latest cached mark price, or at the REST price if no tick has arrived yet. **Delete** removes the position and its history.

### History

<http://localhost:3000/paper/history> has three tabs:

- **Closed Positions**: trades grouped by close date, with overall and per-day win rate, PnL and fees
- **Events**: the latest 100 events (`POSITION_CREATED`, `SL_TRIGGERED`, `TP_TRIGGERED`, `MANUAL_CLOSE`, `SL_UPDATED`, `TP_UPDATED`)
- **Statistics**: summary metrics *(see [Known issues](#-known-issues))*

### Settings

<http://localhost:3000/paper/settings> has taker and maker fees, a funding toggle, a base balance, default SL/TP %, decimal places and timezone. Right now **saving fails** (see [Known issues](#-known-issues)), so the defaults from the database are used.

## 🧮 Calculations

**Unrealized PnL**

```
LONG:  (markPrice - entryPrice) * qty
SHORT: (entryPrice - markPrice) * qty
```

**PnL %**: the price move in the position's favour. It is **not** multiplied by leverage:

```
pnlPercent = unrealizedPnl / (qty * entryPrice) * 100
```

**Fees**: the **taker** rate is charged on both opening and closing, including for limit entries. The maker rate is stored, but nothing uses it.

```
fee = qty * price * takerFee        # default takerFee = 0.04%
```

**Realized PnL** (stored when a position closes) already includes the fees:

```
realizedPnl = grossPnl - feesOpen - feesClose - fundingPnl
```

**Average R-multiple** (Statistics), for closed positions that have an SL:

```
R = (realizedPnl / qty) / |entryPrice - sl|
```

## 🔄 SL/TP trigger logic

| Side | SL triggers when | TP triggers when |
|------|------------------|------------------|
| LONG | `markPrice <= sl` | `markPrice >= tp` |
| SHORT | `markPrice >= sl` | `markPrice <= tp` |

Triggers are checked on every mark-price tick. If both could fire on the same tick, SL wins. The position closes at the tick's mark price, not at the exact SL/TP level, and slippage is not simulated.

## 🗄️ Database

SQLite (better-sqlite3, WAL mode) with 4 tables:

| Table | Contents |
|-------|----------|
| `paper_positions` | Symbol, side, qty, leverage, entry/close price and time, SL/TP, status (`OPEN`/`CLOSED`), realized PnL, open/close fees, funding PnL, notes |
| `paper_fills` | One `OPEN` and one `CLOSE` fill per position: price, qty, fee, timestamp |
| `paper_events` | Event log with a JSON payload |
| `settings` | A single row: fees, funding flag, base balance, number format, timezone, default SL/TP % |

Fills and events are deleted together with their position (`ON DELETE CASCADE`).

## 🔌 API

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/paper/positions` | Create a position (body: see the [example](#example-create-a-position) below) |
| GET | `/api/paper/positions` | List positions, with optional `?status=OPEN\|CLOSED` |
| GET | `/api/paper/positions/:id` | Get one position |
| PATCH | `/api/paper/positions/:id` | Update `sl` and/or `tp` (absolute prices) |
| POST | `/api/paper/positions/:id/close` | Close at the current mark price |
| DELETE | `/api/paper/positions/:id` | Delete a position with its fills and events |
| GET | `/api/paper/stats` | Totals, win rate, average R, best and worst symbol, current balance |
| GET | `/api/paper/events` | Event log: `?positionId=123` or `?limit=100` |
| GET | `/api/paper/stream` | SSE stream: `initial`, `position-update`, `trigger-executed`, `heartbeat` |
| GET | `/api/paper/export` | CSV of closed positions: `?startDate=&endDate=&symbol=` |
| GET | `/api/paper/settings` | Current settings |
| POST | `/api/paper/settings` | Save settings |

### Example: create a position

```bash
curl -X POST http://localhost:3000/api/paper/positions \
  -H 'Content-Type: application/json' \
  -d '{
    "symbol": "BTCUSDT",
    "side": "LONG",
    "sizeMode": "USDT",
    "sizeValue": 1000,
    "leverage": 10,
    "entryType": "MARKET",
    "sl": 2, "slMode": "PERCENT",
    "tp": 4, "tpMode": "PERCENT",
    "notes": "Breakout retest"
  }'
```

## 🔧 Architecture

```
src/
├── app/
│   ├── paper/                # UI: trading page, history/, settings/, components/
│   └── api/paper/            # REST + SSE route handlers
├── lib/
│   ├── db/                   # SQLite connection, schema.sql, queries
│   ├── binance/              # Mark-price WebSocket client, REST price lookup
│   ├── calc/                 # PnL, fee and SL/TP helpers
│   ├── triggers/             # SL/TP trigger engine (EventEmitter)
│   ├── utils/logger.ts       # Small console-based logger
│   └── init.ts               # Restores subscriptions for OPEN positions
└── types/                    # Shared TypeScript types
```

### Restoring state after a restart

The first time any API request touches the database after the server starts, `src/lib/init.ts` runs. It loads all `OPEN` positions, subscribes to their symbols and starts the trigger engine. **SL/TP monitoring only resumes after that first request**, for example when you open the UI.

## 🐞 Known issues

- **CSV export fails.** The query uses `status = "CLOSED"` (double quotes). better-sqlite3 rejects this with `no such column: "CLOSED"`.
- **Saving settings fails.** `POST /api/paper/settings` writes to the columns `fundingEnabled` and `decimalPlaces`, which do not exist (the schema has `enableFunding` and `numberFormat`).
- **The Statistics tab shows mostly zeros.** The page reads fields (`totalTrades`, `winCount`, `avgPnl`, `bestTrade`, `totalFees`, …) that `/api/paper/stats` does not return.
- **Stats are frozen in production builds.** `/api/paper/stats` has no dynamic input, so `next build` renders it once at build time.
- **The history "Net PnL" counts fees twice.** It subtracts the fees from `realizedPnl`, which already includes them.
- **Funding is not simulated.** The toggle has no effect, and `fundingPnl` is always 0.
- **No liquidation, margin or slippage model.** Leverage is only shown, and limit entries fill immediately.

## 🧪 Manual test checklist

- [ ] Create a LONG market position: mark price and PnL update every few seconds
- [ ] Create a SHORT market position: the PnL sign is correct
- [ ] Set a tight SL: the position closes with `SL_TRIGGERED`
- [ ] Set a tight TP: the position closes with `TP_TRIGGERED`
- [ ] Close manually: the position moves to History with `MANUAL_CLOSE`
- [ ] Restart the server and open the UI: OPEN positions get live prices again

## 🛡️ Notes

- **No API keys are required.** Only the public REST price endpoint and the public WebSocket streams are used.
- No real trading takes place.
- The database is stored locally, in `database/paper-trading.db` by default.
- The app has no authentication. Run it only on localhost.

## 📦 Tech stack

| Technology | Purpose |
|------------|---------|
| Next.js 14 (App Router) | UI and API route handlers |
| TypeScript | Language |
| SQLite (better-sqlite3) | Local persistence |
| ws | Binance Futures WebSocket client |
| Server-Sent Events | Real-time updates to the UI |

## 🐛 Troubleshooting

**Mark prices stay at `-`**
- Check `BINANCE_WS_URL`. It must be `wss://fstream.binance.com/market/ws` (see the note under Installation).
- Check that `fstream.binance.com` is reachable from your network or region.
- Look for `Connected to Binance Futures WebSocket` in the server log.

**Positions are not updating**
- Check the browser console for SSE errors. After a connection error, the table reloads the page after 5 seconds.
- Restart the server.

**Database is locked**
- Stop any other process that has `database/paper-trading.db` open.
- Restart the app. SQLite WAL files (`-wal`, `-shm`) are cleaned up automatically.

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). In short: fork, create a branch, make sure `npm run build` passes, run through the manual checklist, and open a pull request.

## 📄 License

MIT. See [LICENSE](LICENSE).
