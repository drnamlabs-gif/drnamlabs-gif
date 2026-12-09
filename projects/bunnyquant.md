# BunnyQuant: market analytics and trading platform

2026 to present · **Role: founder, sole engineer** (data, models, backend, web, iOS, operations)

**Site:** [bunnyquant.com](https://bunnyquant.com) · **Live trading journal:** [bunnyquant.com/journal](https://bunnyquant.com/journal) · **Public code:** [bunnyquant-ios](https://github.com/drnamlabs-gif/bunnyquant-ios), [bunnyquantvn-ios](https://github.com/drnamlabs-gif/bunnyquantvn-ios)

[← back to all projects](../README.md)

## What it is

A production platform that tells a trader how far a market is likely to move and where the risk sits, for crypto,
CME futures, US equities and Vietnamese equities. Run for paying subscribers. The analysis engine is private; the
iPhone clients are published for reading.

## What I built

- **Data.** Live multi-source pipelines for crypto, CME futures, US and Vietnamese equities, and a time-series store.
- **Models.** Probabilistic models of volatility, tail risk and market regime; entry, stop-loss and take-profit levels
  with a movement-and-risk card.
- **Product.** Backend API, web app, and two native Swift/SwiftUI apps (candlestick charts drawn with SwiftUI Canvas,
  anonymous accounts verified with Apple App Attest). [BunnyQuantVN](https://apps.apple.com/us/app/bunnyquantvn/id6758330200)
  is live on the App Store.
- **Validation.** Live sessions are replayed against backtests. This found three sources of false performance
  (optimistic fills, order types the exchange rejects, a timestamp lookahead). Models are frozen before a single
  out-of-sample test, and I trade them live with every fill published in the journal.

## Related research

- *Synchronization Reveals Market Structure That Classical Randomness Tests Cannot Detect.* N. H. Le.
  [arXiv:2610.11028](https://arxiv.org/abs/2610.11028), under review at the North American Journal of Economics and Finance.
