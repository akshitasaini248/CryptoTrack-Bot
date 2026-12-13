# CryptoTrack-Bot (AlphaTrack)

A dark-themed crypto dashboard built with plain HTML, CSS and JavaScript. No build step, no framework and no API key. Everything you save (watchlist, portfolio, alerts) stays in your own browser.

## Features

**Market**
- Top 50 coins by market cap: price, 24h change, 7d change, market cap and a 7-day mini chart
- Market summary: total market cap, 24h volume, BTC dominance and the Fear & Greed Index
- Search, and click a column header to sort
- Click any coin to open a detailed price chart (24h, 7d, 30d, 1y) with hover values, plus 24h high/low, volume and all-time high

**Tools**
- **Portfolio**: add your coins, quantity and buy price. See total value, invested amount and profit/loss, also when you switch currency
- **Price alerts**: set a target price above or below. You get an in-page notice and an optional browser notification
- **Converter**: convert any coin to USD, INR, EUR or another coin
- **News**: latest crypto headlines
- **Watchlist**: star the coins you follow

**General**
- USD, INR and EUR support
- Auto-refresh every 60 seconds, plus a "Force Update Data" button
- If the API is rate limited or offline, the last saved prices are shown with a clear message
- Responsive layout for mobile

## Run it

1. Clone or download this repo.
2. Open `index.html` in any browser, or use the GitHub Pages link.

You need an internet connection because data is fetched directly in the browser.

## Data sources

- [CoinGecko public API](https://www.coingecko.com/en/api): prices, charts and global stats
- [alternative.me](https://alternative.me/crypto/fear-and-greed-index/): Fear & Greed Index
- [CryptoCompare](https://min-api.cryptocompare.com/): news headlines

The free CoinGecko tier is rate limited. If you see "Rate limit reached", wait a minute and press "Force Update Data".

## Notes

- Price alerts are checked each time prices refresh, and only while the page is open in a browser tab. This is a web page, not a background service.
- Browser notifications need permission (Settings tab) and work best on the https GitHub Pages link.
- The portfolio and watchlist can hold coins from the top 50 list.
- No API keys, accounts or secrets are used or stored in this project.

## Roadmap

- More than the top 50 coins
- Portfolio history chart
- Export portfolio to CSV

## Disclaimer

For information only. This is not financial advice.
