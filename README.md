# DyTdr Trading Bot

DyTdr Trading Bot is a Python trading bot for dYdX perpetual markets that:
- discovers statistically cointegrated pairs,
- opens two-leg mean-reversion positions when z-score thresholds are reached,
- and manages exits when spread behavior crosses configured conditions.

## What This Project Contains

- `program/main.py` orchestrates startup, connectivity, pair discovery, and the continuous trading loop.
- `program/func_connections.py` creates and validates the dYdX client.
- `program/func_public.py` collects historical and recent candles.
- `program/func_cointegration.py` computes cointegration, hedge ratio, half-life, and z-score.
- `program/func_entry_pairs.py` scans tradeable pairs and opens new positions.
- `program/func_bot_agent.py` executes two-leg entries with fill/error handling.
- `program/func_exit_pairs.py` monitors live positions and closes qualifying trades.
- `program/func_private.py` handles private account/order operations.
- `program/func_messaging.py` sends Telegram alerts.
- `program/bot_agents.json` persists currently tracked open pair state.
- `program/cointegrated_pairs.csv` persists discovered candidate trading pairs.

## Strategy Lifecycle

1. **Startup**
   - Sends Telegram launch message.
   - Connects to dYdX and verifies account access.
2. **Optional reset**
   - If configured, cancels and closes all open positions.
3. **Pair discovery**
   - Downloads historical candles across ONLINE PERPETUAL markets.
   - Filters for cointegrated pairs that satisfy configured criteria.
   - Writes results to `cointegrated_pairs.csv`.
4. **Continuous loop**
   - Evaluates exits for tracked live pairs (`bot_agents.json`).
   - Evaluates entries based on current z-score and collateral checks.
   - Writes updated live-pair state.

## Prerequisites

- Python 3.9+ recommended
- dYdX v3 API credentials (testnet or mainnet)
- Ethereum private key used by the dYdX client signing flow
- Telegram bot token and chat ID (for alerts)

## Installation

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Required Environment Variables

Create a `.env` file in the repo root (the file is gitignored):

```env
STARK_PRIVATE_KEY_MAINNET=
DYDX_API_KEY_MAINNET=
DYDX_API_SECRET_MAINNET=
DYDX_API_PASSPHRASE_MAINNET=

STARK_PRIVATE_KEY_TESTNET=
DYDX_API_KEY_TESTNET=
DYDX_API_SECRET_TESTNET=
DYDX_API_PASSPHRASE_TESTNET=

ETH_PRIVATE_KEY=

TELEGRAM_TOKEN=
TELEGRAM_CHAT_ID=
```

## Runtime Configuration

Edit `program/constants.py` to control behavior and risk parameters:

- `MODE`: `DEVELOPMENT` (Goerli) or `PRODUCTION` (mainnet)
- `ABORT_ALL_POSITIONS`
- `FIND_COINTEGRATED`
- `MANAGE_EXITS`
- `PLACE_TRADES`
- `RESOLUTION`
- `WINDOW`
- `MAX_HALF_LIFE`
- `ZSCORE_THRESH`
- `USD_PER_TRADE`
- `USD_MIN_COLLATERAL`
- `CLOSE_AT_ZSCORE_CROSS`

## Running Locally

Run from the `program` directory so local state files are resolved correctly:

```bash
cd program
python3 main.py
```

## Cron Operation

Examples from project notes:

- Daily run:
  - `0 12 * * * cd /path/to/dytdr-trading-bot && /bin/timeout -s 2 86330 python3 program/main.py > output.txt 2>&1`
- Every 5 minutes:
  - `*/5 * * * * cd /path/to/dytdr-trading-bot && /bin/timeout -s 2 290 python3 program/main.py > output.txt 2>&1`

Use `crontab -e` to edit and `crontab -l` to verify.

## Important Operational Notes

- The bot currently reads/writes `bot_agents.json` and `cointegrated_pairs.csv` using relative paths.
  - Running with an unexpected working directory may place state files in the wrong location.
- `program/constants.py` includes hardcoded Ethereum RPC provider URLs; consider moving these to `.env`.
- There is no test suite or CI configuration committed in this repository.

## Safety and Risk Reminder

This software can execute real trades. Validate credentials, mode, sizing, collateral thresholds, and market behavior in testnet before any production usage.

