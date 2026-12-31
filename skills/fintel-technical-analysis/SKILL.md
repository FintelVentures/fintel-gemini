---
name: fintel-technical-analysis
description: Describe one US stock's intraday price-volume conditions, session VWAP and benchmark comparison using sampled Investors Exchange bars. Use for technical setups and conditional scenarios. Historical signal testing and predictive pattern validation are not supported.
---

# Intraday technical analysis

Provide research support only. Do not provide personalized investment advice.

Use the Fintel MCP connector for market data. Resolve the stock and any benchmark with `fintel.search_securities`. Reuse the country and symbol returned for each listing. Intraday bars currently support US listings only. If a dependency is absent, denied or empty, describe the gap and limit the analysis to the available evidence. Use public data only.

Call `fintel.get_intraday_bars` with ISO dates for `startDate` and `endDate` spanning at most seven inclusive New York calendar dates, `intervalMinutes` of 1, 5, 15, 30 or 60, and an explicit `session` (`regular`, `premarket`, `afterhours`, `extended`, `all`). Prefer regular sessions unless the question concerns extended trading. Check the adjustment, session, missing-bar and completion metadata. Empty intervals are omitted, not filled. Investors Exchange volume is sampled single-venue volume. It cannot establish consolidated unusual volume and must not be divided by consolidated daily average volume. A partial-session volume comparison needs matching elapsed-session history from the same feed. Report the comparison as unavailable when matching observations are missing.

Inspect `is_complete` and `interval_elapsed` separately. A null `is_complete` means completion is unverified even after an interval has elapsed. For an active interval, `is_complete` is false. Session labels use the New York time zone. Observation timestamps use UTC. Regular buckets anchor at 09:30 and stay within the same session and calendar day. The feed's session labels do not account for holidays or early closes. Do not present them as an authoritative exchange calendar.

For a benchmark comparison, retrieve bars for both listings with identical dates, session and interval. Compare only matching observed boundaries and compatible raw-price windows. Keep the original dates and mark missing benchmark observations. Report each listing's percentage price change and the difference in percentage points. Label the sampled venue and horizon. Raw intraday prices and shares lack adjustments for stock splits and dividends. Withhold cross-action comparisons unless compatible corporate-action evidence establishes the basis. `fintel.get_last_price` can provide separately timed quote context. Keep missing bars visible as gaps.

For session VWAP, divide total returned `notional_volume` by total returned `volume_shares` from the requested session's start. Never average bar VWAPs without volume weights. Because empty minutes are omitted and ingestion completeness is unverified, describe this as VWAP of the returned Investors Exchange trades only. A multi-day or partial-session window must be labeled with its exact boundaries. That window is not automatically a session VWAP or an event-anchored VWAP.

For daily context, `fintel.get_price_bars` supplies a separate daily dataset. Do not mix its adjusted price basis or consolidated volume with raw intraday samples. If a user requests a 20-day breakout, unusual consolidated volume or a technical indicator, use only compatible, sufficient returned inputs and state the formula and warm-up. Do not infer a 20-day setup from seven days of Investors Exchange history or claim provider-unverified adjustments are complete. Report only indicators supported by the returned observations.

When borrow tightening is part of the question, call `fintel.get_borrow_rate` using the advertised inputs for past observations. Compare dated rates and provider-specific available shares only when comparable observations exist. One current observation cannot establish tightening. Present borrow conditions separately from price, volume and benchmark measurements.

Show a compact measurement table with value, period or session, observation timestamp, provider, and limitations, then explain which conditions support or weaken the setup. Describe what would support continuation of the observed move and what would invalidate the setup. Avoid assigning predictive value to a chart pattern. Preserve currency, adjustment rules, calculation version and evidence metadata. Underlying minutes are obtained by repeating the same query with an `intervalMinutes` value of one. Later ingestion revisions may change the bars.

Historical signal testing, win rates, transaction-cost simulations, market breadth, volume profiles, arbitrary anchored VWAP and dedicated indicators remain unsupported by these new tools. Do not claim a pattern has been historically validated. Monitoring requires the user's explicit intent and discovery of supported alert definitions. Technical research alone does not authorize an alert or trade.

Example question: "How is GME trading this session relative to its Investors Exchange VWAP and SPY, and do dated borrow observations show tightening?"

See [evaluation cases](references/evaluation-cases.md) for examples of expected analysis and coverage reporting.

When using `fintel.get_last_price`, distinguish retained trades from `is_eod_fallback`. EOD
fallback has a closing date, not a trade timestamp. Neither category proves live feed freshness.
Use `last_eod_close_date` for daily-close comparisons and `previous_close_date` for the daily-change
baseline. Preserve gaps in session, freshness, range, and volume information. Never combine a retained
older trade with newer daily bars as if they were one observation.

## Optional US options activity

If the user asks whether options activity accompanied a US breakout, check `fintel.get_security_options_activity` for the completed session. Compare the relevant volume percentile with its sample size. Keep EOD contracts separate from intraday equity volume and avoid using later observations as intraday signals.

Use available tools only. Cite the actual Cboe session. Daily volume cannot establish trade direction. Only cite subsequent open interest for matched contracts within the research cutoff. Flag partial coverage and preserve missing values.

## Recurring research

For session monitoring, compare equal elapsed market windows and preserve the sampling and benchmark caveats. Exclude market holidays. Historical pattern validation remains outside this workflow. Offer recurring research only when it serves the research objective and the host supports scheduling with these tools. Obtain authorization before creating a schedule or saving research state.
