# Trading Exit System

This project is a trading exit management system that integrates with the [Alpaca](https://alpaca.markets/) API for brokerage and market data, as well as the Polygon.io API for real-time market data. It monitors positions, watchlists, and account information, and can place, modify, and cancel orders based on certain conditions (e.g., breaks of the high of day (HOD), trailing stops, dynamic stops, and automated take-profit logic).

**Key Features:**

- **Automated High-of-Day Break Detection:**  
  Detects when a symbol breaks its HOD and triggers an entry order.
- **Position Management:**  
  Tracks open positions, calculates real-time profit/loss, and executes dynamic or trailing stops.

- **Profit Targets and Pyramiding:**  
  Automatically takes partial profits at pre-defined profit targets, and pyramids into the position at higher profit thresholds.

- **Watchlist Management:**  
  Dynamically updates a watchlist of symbols from REST data and real-time aggregates.

- **Real-Time Market Data:**  
  Uses the Polygon.io WebSocket feed for quotes, trades, and aggregates, ensuring near real-time responsiveness.

- **Graceful Error Handling and Retries:**  
  Includes retry logic (`retryOperation`) to handle transient network errors (e.g., `ECONNRESET`, rate limits, 5xx responses). The system attempts multiple times before giving up, improving reliability.

- **Interactive Dashboard:**  
  A curses-based dashboard (using `blessed` and `blessed-contrib`) for real-time visualization of positions, watchlist, orders, warnings, errors, and account summary.

## Getting Started

### Prerequisites

- Node.js (LTS version recommended)
- NPM or Yarn package manager
- An Alpaca account with API keys
- A Polygon.io subscription (if required) and API key
- A `config.json` file with necessary credentials and settings

### Configuration

Create a `config.json` in the project root directory. It should contain:

```json
{
  "alpaca": {
    "keyId": "your_alpaca_key_id",
    "secretKey": "your_alpaca_secret_key",
    "paper": true
  },
  "polygon": {
    "apiKey": "your_polygon_api_key"
  },
  "autoWatchlist": {
    "enabled": true,
    "priceRange": { "min": 1, "max": 100 },
    "changePercMin": 5,
    "volumeMin": 100000,
    "minOneMinuteRangeCents": 20,
    "maxAllowedSpreadCents": 20
  },
  "logging": {
    "excludedMessages": []
  },
  "pollingIntervals": {
    "orderStatus": 2000,
    "positionRefresh": 5000,
    "watchlistRefresh": 60000
  },
  "orderSettings": {
    "hodOffsetCents": 5,
    "entryLimitOffsetCents": 25,
    "initialEntryQty": 100,
    "stopOffsetCents": 10,
    "pyramidOffsetCents": 10,
    "profitTargets": [],
    "dynamicStops": [],
    "pyramidLevels": [],
    "trailingStopOffsetCents": 10,
    "initialEntryOffsetCents": 2,
    "orderTimeoutMs": 5000,
    "stopLimitOffsetCents": 5
  }
}
```

## Error Handling & Retry Logic

This system uses retryOperation to handle transient errors such as ECONNRESET or API rate limits (429) and server errors (5xx). Operations like fetching account info, positions, or placing orders are wrapped with retry logic.

If a network or server error is encountered, the system will:

## Log a warning message and attempt the operation multiple times.

- If all attempts fail, it will log an error, but the application continues running, allowing recovery from transient issues without crashing.
- Global error handlers for uncaughtException and unhandledRejection are also in place. They log errors to the dashboard and to the logger, ensuring you have visibility into unexpected issues.

## Customization

- Tiers and Strategies: Adjust tiers.json and config.json to customize thresholds, profit targets, offset values, and how the system responds to breakouts.

- Retry Parameters: Change the retries and delay in retryOperation calls to suit your reliability and latency needs.

- Excluded Messages: Use excludedMessages in config.json to filter out less important INFO messages from the dashboard.
# momentum-trader
