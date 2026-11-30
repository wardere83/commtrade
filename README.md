# Bulle Trade Terminal

A Bloomberg-style terminal for international shipping trade — built entirely on **free data sources**.

**Live demo:** https://wardere83.github.io/commtrade/

## What it does

- **Live vessel map** — real-time ship positions from the [AISStream.io](https://aisstream.io) free tier, plotted on OpenStreetMap with the OpenSeaMap nautical overlay
- **Markets panel** — delayed free quotes (Stooq): Baltic Dry Index (dry-bulk freight benchmark), sugar, crude oil, Brent, natural gas, wheat, corn, copper
- **Port watch** — Santos, Lagos, Mombasa, Mogadishu, Djibouti, Rotterdam, Singapore, Seattle/Tacoma; anchored/moored vessel counts near each port are estimated live from the AIS feed as a congestion signal
- **Vessel detail** — click any vessel for name, MMSI, IMO, type, destination, ETA, speed, course, and navigational status

## Getting live data

1. Go to [aisstream.io](https://aisstream.io) and sign in with GitHub — the API key is free, no card required
2. Paste the key into the terminal and click **Connect**
3. The key is stored only in your browser (localStorage), never sent anywhere except AISStream

## Honest limits of the free stack

- Free AIS is **coastal-weighted**: satellite coverage is the paid tier, so mid-ocean vessels can disappear for stretches
- Prices are **delayed** public quotes, not a real-time exchange feed
- Free data tiers prohibit **commercial redistribution** — this is a working prototype/personal terminal, not yet a sellable product

## Roadmap

- **Phase 1 (this repo):** read-only dashboard on free AIS + prices for any trade lane
- **Phase 2:** shipment layer — bills of lading, letters of credit, customs status per voyage
- **Phase 3:** predictive layer — ETA prediction, delay alerts, demurrage cost alerts

## Files

- `index.html` — the entire terminal (single file, no build step)

---
Author: Hassan Wardere
