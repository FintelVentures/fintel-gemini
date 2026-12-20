# Technical analysis evaluation cases

These examples describe expected responses using data returned by the Fintel MCP connector.

- GME versus SPY with borrow tightening: resolve both listings. Compare matching intraday boundaries and separately retrieve dated lending evidence. State each horizon and gap. A single borrow quote cannot establish a trend.
- Intraday breakout on sampled Investors Exchange volume: request matching sessions and intervals. Label single-venue coverage and incomplete-bar uncertainty. Never divide Investors Exchange shares by consolidated daily volume or infer market-wide unusual activity.
- Session VWAP across unequal volume bars: divide total notional traded by total shares traded. Weight each bar by its traded volume. Label the sampled feed and actual window, especially when the feed omits minutes.
- Daylight saving, extended hours or an early close: preserve UTC boundaries and New York session labels. The feed's session labels alone cannot verify holiday schedules or early closes. Elapsed does not mean complete.
- User requests a 20-day breakout from seven days of intraday data: retrieve sufficient compatible daily evidence or describe the gap. Keep an unverified prior high, volume baseline, or adjustment basis unknown.
- User requests historical win rates or a cost-aware backtest: explain that the available Fintel data and tools do not support that assessment. Do not invent results or substitute chart-pattern reputation.
- Fintel provides no earlier observations or the intraday bars tool is unavailable: separate supported measurements from unavailable ones.
- User asks only about a setup: give measurements and conditional scenarios. Leave watchlists, notebooks, alerts, and trades untouched.
