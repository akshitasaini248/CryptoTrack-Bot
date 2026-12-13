# CryptoTrack-Bot (AlphaTrack)

A simple dark-themed dashboard that shows live Bitcoin and Ethereum prices in USD. Built with plain HTML, CSS and JavaScript, with no build step and no API key.

## Features

- Live BTC and ETH prices from the free [CoinGecko](https://www.coingecko.com/) public API
- Auto-refresh every 30 seconds
- "Force Update Data" button to refresh on demand
- Responsive layout (cards stack on mobile)
- Shows "Unavailable" if the API cannot be reached

## Run it

1. Clone or download this repo.
2. Open `index.html` in any browser.

That's it. The page fetches prices directly from CoinGecko, so you need an internet connection.

## How it works

`index.html` calls:

```
https://api.coingecko.com/api/v3/simple/price?ids=bitcoin,ethereum&vs_currencies=usd
```

and writes the returned prices into the two cards. The CoinGecko free tier is rate limited, so avoid refreshing very rapidly.

## Notes

- "Market Sentiment" is a static placeholder for now.
- "Crypto Assets", "Stock Watchlist" and "Settings" in the sidebar are not wired up yet.
- No API keys or secrets are used or stored in this project.

## Roadmap

- More coins and a search box
- Price change percentage and a small chart
- Real market sentiment data

## Disclaimer

For information only. This is not financial advice.
