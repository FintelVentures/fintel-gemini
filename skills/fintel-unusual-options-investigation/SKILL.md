---
name: fintel-unusual-options-investigation
description: Scan the US market for unusual options events or investigate flagged trades for one security. Use for sweeps, blocks, complex prints and same-session flow context.
---

# Unusual-options investigation

Provide research support only. Do not provide personalized investment advice.

Resolve the listing with `fintel.search_securities`, then reuse the returned identifiers and name.
Inspect the live schemas and entitlement results. Public read-only research needs no private tools.

For market-wide sweeps, blocks or complex-flow discovery, start with
`fintel.scan_unusual_option_flow`. Use a bounded US session and requested filters such as
signal, minimum premium or days to expiry. Check default exclusions and returned pagination.
Report the scanned coverage before selecting a listing for investigation. Use
`fintel.get_options_flow_leaderboard` for a completed-session bullish or bearish score ranking.
The leaderboard ranks securities, while the scanner returns matching events. If the scanner is
unavailable or denied, report that gap. A separately requested score ranking or single-listing
investigation can proceed using its own tools.

For an explicit Options Viewer request, start with the matching scanner or ranking
tool. Use `limit` set to `25` for market scans or single-ticker prints and `limit` set to `10` for score rankings
unless the user asks for a different size. For the individual print view set `group_by` to `trade` when calling
`fintel.get_security_unusual_option_flow`. If the view is unavailable, use the structured tool
result for a dated summary.

Choose a bounded US trade session. Use `fintel.get_security_unusual_option_flow` with the supported
`date` argument when the request names a session. The default `event` setting for `group_by` can include
recorded events, inferred clusters and standalone flagged prints. Set `group_by` to `trade` to
inspect individual flagged prints. Keep event and constituent totals separate. For supporting
prints use `fintel.get_security_option_flow`. Its current schema accepts pagination but has no
session-date filter, so verify the dates of returned prints. The aggregate from
`fintel.get_security_option_flow_summary` covers the latest completed observed session. Use it
for a comparison only when its date and coverage match, and report unavailable same-session
context otherwise. Follow the returned cursor and disclose any unexamined remainder.

For key observations show returned trade identifiers, execution time, contract/strike/expiry,
size, premium and units, bid/ask context, inferred direction and flag reason. Do not fabricate
missing fields, multipliers, correction status or historical baselines. Only calculate ratios
when numerator/denominator units and windows align, showing the inputs and formula. Missing
normal-volume history prevents a statistical claim that activity is unusual relative to normal.

Explain possible directional interest, hedging, closing trades, multi-leg activity and liquidity
as alternatives without asserting any intent or linkage not established by data. Sweeps alone do
not prove informed trading; volume above open interest does not establish new opening positions.
Use optional dated earnings-calendar, chain, IV or current-range evidence only when relevant.
Range timeout/unavailable states are gaps, not zero ranges. Premium/IV ranges are scenarios,
not confidence intervals or isolated earnings variance. Do not forecast a move from max pain.

Return the assessment, representative trades, same-window context, alternative explanations,
contrary evidence, unresolved questions, change conditions and coverage. If a required tool is
failed/denied, a full investigation is unavailable; report only the supported partial evidence.
An empty unusual-trade response is limited coverage and is not proof of no market activity.

## Recurring research

When the user has an ongoing objective covered by this skill, check `fintel.get_recurring_research_workflows` for `options-market-intelligence` if available. Use the returned cadence and caveats as reference data when proposing timing. Compare compatible dated observations using the evidence tools named in this skill. Use the recurring investment research skill for authorized setup. Report coverage gaps before concluding that nothing material changed. Offer recurring execution only when it serves the research objective and the host supports scheduling with these tools. Obtain authorization before creating a schedule or saving research state.
