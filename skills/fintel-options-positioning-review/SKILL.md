---
name: fintel-options-positioning-review
description: Review Cboe end-of-day option chains, volume, open interest, implied volatility, and modeled exposure for a US listing or the retained market population.
---

# Options positioning review

Research domains — Options & Derivatives.

Resolve the US listing and use the latest available completed session. Check the quote date before comparing sources or describing the result as recent. For a single requested measure, call only the relevant tool.

- Use `fintel.get_security_option_chain` for contracts and strikes. Retain quote dates and expiry. Use the returned coverage and pagination when comparing strikes.
- Use `fintel.get_security_options_sentiment_history` and `fintel.get_security_options_sentiment_by_expiration` for dated call/put counts, ratios and trends. Use `fintel.get_security_option_open_interest_changes` to compare matched contracts across retained dates. Flag splits, open-interest reporting lag and incomplete sides.
- For a listing's unusual volume and what happened to reported open interest afterward, use `fintel.get_security_options_activity`. Report the session and comparable observation count with each percentile. Describe next-session OI changes only for matched contracts in the target day's buckets. Flag partial matches, missing next sessions, and split crossings. Use active_series and largest_series_share_pct to distinguish broad participation across series from volume concentrated in one series. Neither measure identifies traders.
- Use `fintel.get_security_options_positioning_walls` for nearby OI concentrations. Check each side’s coverage before discussing rankings. Separate movement of the leading strike from OI change at the same strike. Report persistence as an observed streak capped at 20 sessions. Signed gamma assumes positive calls and negative puts. Dealer positioning and price barriers are unverified.
- For high activity, use `fintel.get_market_options_activity`. This compares completed-session volume with same-date reported open interest. Where available, unsigned premium is estimated from VWAP times volume times the standard contract multiplier. Preserve the reported coverage and amount units.
- Use `fintel.get_security_implied_volatility` for volatility by expiry, `fintel.get_security_range_forecast` for modeled ranges, and `fintel.get_security_gamma_exposure` for modeled exposure. State assumptions and avoid converting model output into a forecast probability or observed positions.
- Use `fintel.get_market_options_context` for retained-market volume and open-interest ratios. Keep index observations and futures settlements on their own dates.

Describe volume and open interest as separate measurements. An EOD chain cannot identify sweeps, individual trades, aggressor side, opening or closing activity, or investor intent. Preserve nulls and say when a requested observation is unavailable.
