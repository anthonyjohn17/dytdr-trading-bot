# DyTdr Trading Bot (`dytdr-trading-bot`)

## 1. Project Purpose

This repository implements DyTdr Trading Bot, an automated pairs-trading bot for dYdX perpetual markets using a cointegration and mean-reversion approach. It discovers candidate market pairs from historical data, opens two-leg trades when spread z-score thresholds are hit, and exits when configured spread-cross logic triggers.

## 2. Repository Layout

- `requirements.txt`  
  Python dependency lock list for runtime, exchange client, statistics, and utility packages.

- `cron.txt`  
  Cron examples for scheduled operation and command snippets (`crontab -e`, `crontab -l`).

- `usefullinks.txt`  
  External references (API docs, examples, blog links, cron helper link).

- `program/`  
  All runtime source code and local bot state artifacts.
  - `main.py`: orchestration entrypoint
  - `constants.py`: runtime mode flags, thresholds, credentials sourcing, provider settings
  - `func_connections.py`: dYdX client initialization
  - `func_public.py`: market/candle data retrieval
  - `func_cointegration.py`: statistical routines and pair selection
  - `func_entry_pairs.py`: entry scanning and two-leg trade opening
  - `func_bot_agent.py`: trade execution lifecycle and fill handling
  - `func_exit_pairs.py`: exit scanning and close execution
  - `func_private.py`: private account/order helpers and abort-all flow
  - `func_utils.py`: numeric/time helper utilities
  - `func_messaging.py`: Telegram notifications
  - `bot_agents.json`: persisted open trade state
  - `cointegrated_pairs.csv`: persisted candidate pairs from discovery

## 3. Runtime Architecture

### 3.1 Orchestration (`program/main.py`)

`main.py` controls the full lifecycle:

1. Sends startup Telegram alert.
2. Connects to dYdX client.
3. Optionally closes all open positions (`ABORT_ALL_POSITIONS`).
4. Optionally recomputes cointegrated pairs (`FIND_COINTEGRATED`).
5. Enters an infinite loop:
   - exit management (`MANAGE_EXITS`)
   - entry management (`PLACE_TRADES`)

Any critical exception in these phases sends a Telegram alert and exits the process.

### 3.2 Connectivity Layer (`program/func_connections.py`)

- Builds a `dydx3.Client` using:
  - host (`HOST`) from mode selection
  - API key credentials
  - Stark private key
  - Ethereum private key from `.env`
  - Ethereum address and Web3 HTTP provider
- Confirms connectivity by fetching account info and printing account ID + quote balance.

### 3.3 Market Data Layer (`program/func_public.py`)

- `get_candles_recent`: fetches recent candles (limit 100) for one market.
- `get_candles_historical`: fetches multiple historical windows and returns timestamped close data.
- `construct_market_prices`: builds a merged DataFrame for all ONLINE/PERPETUAL markets and drops any columns with NaNs.

This module powers both discovery-time and runtime signal calculations.

### 3.4 Statistical Signal Layer (`program/func_cointegration.py`)

- `calculate_cointegration(series_1, series_2)`:
  - runs Engle-Granger cointegration test (`statsmodels.coint`)
  - estimates hedge ratio via OLS
  - computes spread half-life
  - returns a cointegration flag plus parameters
- `calculate_zscore(spread)`:
  - computes rolling mean/std z-score using `WINDOW`
- `store_cointegration_results(df_market_prices)`:
  - scans all market combinations
  - filters using p-value/t-stat + half-life constraints
  - writes `cointegrated_pairs.csv`

### 3.5 Entry Execution (`program/func_entry_pairs.py`)

Process:
1. Loads `cointegrated_pairs.csv`.
2. Fetches fresh candles for each pair.
3. Computes current z-score using stored hedge ratio.
4. Applies entry threshold (`ZSCORE_THRESH`).
5. Validates no current open positions for either market.
6. Computes side, acceptable prices, and sizes from `USD_PER_TRADE`.
7. Validates min order size and free collateral (`USD_MIN_COLLATERAL`).
8. Uses `BotAgent` to open both legs and track status.
9. Persists live pair state to `bot_agents.json`.

### 3.6 Bot Agent and Fill Handling (`program/func_bot_agent.py`)

`BotAgent` manages two-leg order sequencing:

- Places leg 1, confirms fill state, and handles cancellation/error paths.
- Places leg 2 only if leg 1 succeeds.
- If leg 2 fails, attempts to close leg 1 with failsafe price.
- On severe failure paths, sends Telegram alert and aborts execution.

Status fields persisted include market IDs, order IDs, sides, sizes, timestamps, z-score, half-life, hedge ratio, and pair status.

### 3.7 Exit Management (`program/func_exit_pairs.py`)

Process:
1. Loads tracked open pairs from `bot_agents.json`.
2. Verifies exchange records still match tracked orders.
3. Recomputes current spread z-score.
4. Applies close logic when configured (`CLOSE_AT_ZSCORE_CROSS`):
   - z-score has crossed sign relative to entry
   - magnitude condition is satisfied
5. Places reduce-only close orders for both legs.
6. Saves unresolved/remaining positions back to `bot_agents.json`.

There is an explicit extension point to add additional exit logic.

### 3.8 Private Helpers (`program/func_private.py`)

- `place_market_order`: creates FOK market orders with short expiration.
- `check_order_status`: reads individual order state.
- `is_open_positions`: checks whether a market currently has open positions.
- `abort_all_positions`: cancels all orders and closes all open positions, then clears `bot_agents.json`.

## 4. Configuration and Flags

`program/constants.py` defines:

- Environment mode:
  - `MODE` (`DEVELOPMENT` or `PRODUCTION`)
- Startup/loop controls:
  - `ABORT_ALL_POSITIONS`
  - `FIND_COINTEGRATED`
  - `MANAGE_EXITS`
  - `PLACE_TRADES`
- Data and strategy params:
  - `RESOLUTION`
  - `WINDOW`
  - `MAX_HALF_LIFE`
  - `ZSCORE_THRESH`
  - `USD_PER_TRADE`
  - `USD_MIN_COLLATERAL`
  - `CLOSE_AT_ZSCORE_CROSS`
- Host and provider mapping based on mode.

## 5. Environment Variables

The project expects `.env` values for:

- Mainnet dYdX keys:
  - `STARK_PRIVATE_KEY_MAINNET`
  - `DYDX_API_KEY_MAINNET`
  - `DYDX_API_SECRET_MAINNET`
  - `DYDX_API_PASSPHRASE_MAINNET`
- Testnet dYdX keys:
  - `STARK_PRIVATE_KEY_TESTNET`
  - `DYDX_API_KEY_TESTNET`
  - `DYDX_API_SECRET_TESTNET`
  - `DYDX_API_PASSPHRASE_TESTNET`
- Ethereum key:
  - `ETH_PRIVATE_KEY`
- Telegram:
  - `TELEGRAM_TOKEN`
  - `TELEGRAM_CHAT_ID`

`.env` is already ignored by git in `.gitignore`.

## 6. Data and State Artifacts

- `program/cointegrated_pairs.csv`
  - Generated by discovery step.
  - Used by entry logic as candidate universe.

- `program/bot_agents.json`
  - Live position/order tracking state.
  - Read by exit logic and updated after entry/exit operations.

Because these files are read and written using relative paths, current working directory matters at runtime.

## 7. Dependencies and Technology Stack

Core categories from `requirements.txt`:

- Exchange + chain:
  - `dydx-v3-python`, `web3`, `eth-*`, `rlp`
- Numerical/statistical:
  - `numpy`, `pandas`, `scipy`, `statsmodels`, `sympy`
- Configuration/HTTP:
  - `python-decouple`, `requests`
- Tooling dependencies included:
  - `pytest`, `tox`, `pycodestyle`

No project-level test/lint/build configuration files are currently present.

## 8. Operations and Scheduling

`cron.txt` provides scheduling examples:

- Daily run with timeout
- Every 5-minute run with timeout

Operational recommendation: ensure cron uses a working directory aligned with `program/` state file expectations, and write logs to a predictable absolute path.

## 9. Known Limitations and Risks

1. **No committed automated tests**
   - Runtime behavior is not protected by test coverage in this repo state.
2. **No CI pipeline artifacts**
   - No automated static checks, tests, or release validation are configured.
3. **Relative path dependence**
   - Local state file paths can break under different execution directories.
4. **Hardcoded provider URLs in constants**
   - Better moved into environment variables for safer operational control.
5. **Infinite loop strategy**
   - Process-level resiliency/restart and log management must be handled externally (cron/process supervisor).

## 10. Suggested Next Documentation/Engineering Improvements

- Add an `.env.example` template with all required variables.
- Add a `run.sh` helper that sets directory and executes `program/main.py`.
- Add baseline tests for cointegration calculations and side/size logic.
- Add a CI workflow for lint + tests.
- Externalize provider URL(s) and account address to environment-level config.
- Add structured logging and runbook for failure recovery.

