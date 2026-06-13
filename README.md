# Polymarket Copy Bot

> Track top Polymarket wallets and mirror their trades in a paper-trading simulator, with filtering, live PnL, and a real-time web dashboard.

[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e.svg)](LICENSE)
![Python](https://img.shields.io/badge/python-3.10%2B-3776AB.svg)

## Overview

Polymarket Copy Bot polls the Polymarket activity API for a set of tracked wallets, detects their new buys and sells, and runs each signal through a configurable filter (entry-price band, ROI threshold, position limits, dedup window). Qualifying buys are executed against a simulated paper-trading balance with modeled slippage, gas, and fill rejection; open positions are marked to market from live order-book prices and settled automatically when their market resolves. A Flask dashboard exposes positions, PnL, a live event feed, and wallet management. It is intended for research and strategy testing — live on-chain order placement is not yet implemented (see [Status](#status)).

## Features

- Multi-wallet tracking by polling the Polymarket activity API on a configurable interval.
- Copy filter: entry-price band, minimum ROI, maximum concurrent positions, duplicate-position guard, and a time-based market+side dedup window.
- Paper trading against a persisted balance, with modeled latency, slippage, gas, and a fill-or-kill rejection rate.
- Automatic settlement: polls the CLOB markets endpoint for resolution and credits wins / records losses.
- Live mark-to-market PnL from a CLOB WebSocket price stream with a REST order-book fallback.
- Whale-exit alerts when a tracked wallet sells a position you currently hold.
- Profile resolver: add wallets by profile URL, username, or `0x` address.
- Flask web dashboard with a Server-Sent Events live feed and a REST API for status, positions, trades, and wallet/pause controls.
- Optional bearer-token auth on the dashboard API via an environment variable.
- Atomic JSON persistence of positions and trade history; balance persisted to a sidecar file.

## Tech stack

- Python 3.10+ with `asyncio`
- `aiohttp` for async HTTP polling
- `websockets` for the live price stream
- `requests` for the profile resolver
- Flask + `flask-cors` for the dashboard and REST/SSE API
- TOML configuration via `tomli` (falls back to the stdlib `tomllib` on 3.11+)
- JSON file storage for positions, trades, and balance

## Architecture

The bot is composed of seven Python modules wired together in `bot.py`:

- `bot.py` — entry point; loads config, initializes components, and runs the async tasks plus the dashboard thread.
- `tracker.py` — polls the activity API per tracked wallet, deduplicates by transaction hash, and emits `TradeEvent`s.
- `copier.py` — filters trade events, performs paper fills, runs the settlement loop, and maintains the dashboard event feed and balance.
- `positions.py` — thread-safe open/closed position store with live PnL and atomic JSON persistence.
- `prices.py` — live price engine: CLOB WebSocket stream plus REST order-book fallback, pushed onto open positions.
- `resolver.py` — resolves a profile URL, username, or address to a Polymarket proxy wallet.
- `dashboard.py` — Flask app serving the single-page UI, REST API, and SSE feed.

## Getting started

### Prerequisites

- Python 3.10 or newer
- `pip`

### Installation

```bash
git clone https://github.com/gnanam1990/polymarket-copy-bot.git
cd polymarket-copy-bot
pip install -r requirements.txt
```

### Configuration

Copy the example config and edit it (the bot will also auto-copy it on first run if `config.toml` is missing):

```bash
cp config.example.toml config.toml
```

Settings in `config.toml`:

| Section / key | Purpose |
|---|---|
| `mode.paper` | `true` for simulation, `false` for live (live execution is not implemented). |
| `mode.paper_balance` | Starting paper balance in USDC. |
| `copy.min_profit_pct` | Minimum ROI percent required to copy a buy. |
| `copy.max_entry_price` | Maximum entry price (decimal, e.g. `0.70`). |
| `copy.min_entry_price` | Minimum entry price; skips dust trades. |
| `copy.position_size` | USDC committed per copied trade. |
| `copy.max_positions` | Maximum concurrent open positions. |
| `copy.dedup_window_secs` | Suppress the same market+side within this many seconds. |
| `wallets.track` | List of wallet addresses to track on startup. |
| `poll.interval_secs` | Activity-API polling interval. |
| `poll.trades_per_wallet` | Number of recent trades fetched per wallet per poll. |
| `dashboard.enabled` | Whether to start the web dashboard. |
| `dashboard.port` | Dashboard port (default `8080`). |

Environment variables read by the code:

| Variable | Purpose |
|---|---|
| `BOT_API_TOKEN` | If set, requires `Authorization: Bearer <token>` (or `?token=` for the SSE feed) on dashboard API endpoints. Unset means open local access. |

### Running

```bash
python bot.py                  # uses config.toml (paper mode by default)
python bot.py --config my.toml # use a custom config file
```

The dashboard is served at `http://localhost:8080` (or the configured port). Press Ctrl+C to stop.

## Usage

Wallets can be added three ways; all formats are resolved to a proxy wallet:

```
https://polymarket.com/profile/<username>   # profile URL
<username>                                   # username
0x000d257d2dc7616feaef4ae0f14600fdf50a758e  # direct address
```

| Method | How |
|---|---|
| Config | Add addresses to `wallets.track` in `config.toml`. |
| Dashboard | Use the add-wallet field in the UI. |
| API | `POST /api/wallet/add` with `{"input": "<url/username/0x...>"}`. |

### Dashboard API

| Endpoint | Method | Description |
|---|---|---|
| `/` | GET | Single-page dashboard UI. |
| `/api/status` | GET | Mode, balance, position/wallet counts, PnL. |
| `/api/positions` | GET | Open positions with live prices. |
| `/api/wallets` | GET | Tracked wallets. |
| `/api/wallet/add` | POST | Add a wallet — `{"input": "..."}`. |
| `/api/wallet/remove` | POST | Remove a wallet — `{"wallet": "0x..."}`. |
| `/api/trades` | GET | Recent trade history. |
| `/api/feed` | GET | Server-Sent Events live stream. |
| `/api/pause` | POST | Pause tracking and copying. |
| `/api/resume` | POST | Resume tracking and copying. |

## Project structure

```
.
├── bot.py                 # entry point / orchestration
├── tracker.py             # activity-API poller, emits TradeEvent
├── copier.py              # filtering, paper fills, settlement loop
├── positions.py           # position store + PnL + persistence
├── prices.py              # WebSocket + REST price engine
├── resolver.py            # profile/username/address → proxy wallet
├── dashboard.py           # Flask UI, REST API, SSE feed
├── config.example.toml    # example configuration
├── requirements.txt
└── LICENSE
```

Runtime state is written to a `data/` directory (`positions.json` and `balance.txt`), which is git-ignored.

## Status

Research / paper-trading tool. The tracking, filtering, paper-fill simulation, position management, settlement, live pricing, and dashboard are implemented and functional. Live on-chain order placement is **not implemented**: setting `mode.paper = false` routes to a stub that only logs the intended order, and there is no order-signing dependency in `requirements.txt`. Use it for strategy research and simulation, not for placing real trades. External Polymarket API responses can vary, so treat results as best-effort.

## License

[MIT](LICENSE)
