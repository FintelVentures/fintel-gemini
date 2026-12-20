---
name: fintel-options-positioning-review
description: Reconcile one stock's options flow, expiration positioning, implied volatility and gamma evidence. Use for an options market briefing or event positioning; use unusual-options-investigation to investigate individual flagged trades.
---

# Options positioning review

Provide research support only. Do not provide personalized investment advice.

Use Fintel's authenticated MCP connector and inspect the live tool catalog and entitlement results. Resolve the listing with `fintel.search_securities` first, then reuse the returned country, symbol and company name. Ask for clarification if identity is ambiguous. This is public, read-only research; private account reads and mutations are unnecessary.

Required evidence failures must remain explicit coverage gaps. Empty data does not establish a positive or negative signal. Preserve source dates, units, currencies, missing values and truncation metadata. Cite material observations, distinguish facts from interpretation and assumptions, and write in the user's language. End with a concise coverage note and a relevant next verification step. Do not replace missing Fintel observations with model memory.

For a full briefing, use `fintel.get_security_options_flow_sentiment`,
`fintel.get_security_options_sentiment_by_expiration`, `fintel.get_security_implied_volatility`
and `fintel.get_security_gamma_exposure`. If coverage is uncertain, start with
`fintel.get_security_options_availability`. For a narrower question, choose the relevant tools.

For an explicit Options Viewer request, call the tool for the requested
view first. Use `fintel.get_security_option_chain` with `limit` set to `24` per side for the chain,
`fintel.get_security_options_expiration_analysis` for 0DTE, and the positioning-walls or gamma
tool for those views. Let the user load further pages, expiries, or 0DTE detail in the viewer.
If Gemini CLI only displays the tool result, summarize that structured evidence.

| Question | Evidence to add |
| --- | --- |
| Where is open interest concentrated? | If the live walls schema exposes `expiration`, use `fintel.get_security_options_positioning_walls` with the exact listed expiry. Omission uses the nearest usable expiry. On older servers, use the filtered chain for other expiries and label those rows as chain open interest. Report the returned expiry, expected-range basis and selection bounds for walls. Use `fintel.get_security_max_pain` for a requested payout-minimizing strike by expiry. Date it to the OI snapshot. |
| What is happening at a strike? | Use `fintel.get_security_option_chain` for dated contracts and root/delivery, then `fintel.get_security_options_strike_activity` for session premium and trades. Bound the chain by expiry and strike and inspect per-side pagination. Use `fintel.get_security_option_open_interest_changes` for observed OI changes between returned snapshots. Compare matched contracts and inspect missing baselines. Changes cannot identify opening or closing intent for individual trades. |
| Has volatility or sensitivity shifted? | Use `fintel.get_security_implied_volatility_history` with a bounded `history_days` and inspect quote dates and per-field freshness. Use `fintel.get_security_options_greeks_history` for call/put/total EOD averages and preserve split-date warnings. These aggregates can shift when chain composition changes. |
| Is flow concentrated by premium or expiry? | Use `fintel.get_security_options_premium_sentiment` for completed-session premium trends and `fintel.get_security_options_expiration_analysis` for expiry buckets. Request `include_detail` set to `true` on expiration analysis when 0DTE intraday buckets, strikes or the heatmap are needed. |

When `preview` in the response's `meta` section is true, report the available sessions and any withheld fields. A single
session supports a snapshot, so leave multi-session trends unassessed. Compute an expiration
put/call ratio only when both sides are present on the same basis.

Check coverage and timestamps first, then select optional positioning, flow or volatility detail according to the user's question. Explain flow, positioning, volatility, gamma, counterevidence and coverage, matching sessions before interpreting agreement or disagreement.

Require gamma units, formula, multiplier, dollar scaling, move size and position-sign assumptions before interpreting exposure or walls; modeled open-interest exposure is not observed dealer inventory. Require quote quality and construction metadata before interpreting IV surfaces. Keep close/last-trade prices, EOD quotes, nominal 15:45 Greeks/spot and session volume/open interest separate. Check chain selection bounds, omitted counts and pagination before treating contracts as the universe. Inspect per-field IV-history dates, age and carry-forward provenance; repeated values alone do not prove a bug or freshness.

Treat put-heavy activity, max pain and unusual trades as evidence to investigate, never standalone directional predictions. Direction is inferred; opening/closing, hedging and multi-leg intent may be unknown. Dealer gamma and walls depend on model assumptions, not known dealer books or guaranteed support/resistance. Do not infer who owns calls/puts, turn max pain into a forecast or promise price moves. Missing entitlements or strikes are gaps, not neutral signals.

Example: “What do ABC's options positions imply around earnings?”

Lead with flow, expiry concentration, volatility and modeled gamma. Cite dated observations
and explain counterevidence and what would change the assessment. For optional ranges use
`fintel.get_security_current_range` or `fintel.get_security_range_forecast`. Retain the method,
input and expiry dates and any errors. Premium/IV ranges have no calibrated probability.

For volatility questions, the IV summary includes `expirationSummary` in the research section (ATM IV, 25-delta put-minus-call skew and straddle-implied moves) and `termStructureShape` in that section. Distinguish an inverted front pair from a mixed or fully backwardated curve. Use `include_detail` set to `true` for contract inputs. For earnings questions, set `include_earnings` to true and bound prior reports with `earnings_limit` (1–40, default 8). Preserve missing reactions, sample counts and snapshot-relative event inclusion. The full-expiry straddle premium and historical first-session earnings reaction have different horizons; their comparison is descriptive context, not earnings-isolated variance, a forecast or a historical implied-versus-realized backtest. If next earnings is missing from IV, use `fintel.get_security_earnings_calendar` with an explicit
forward window, then check issuer investor relations if needed and available. For an independently sourced date,
cite it and compare announcement timing with the quote and expiry dates. If timing is unresolved,
report the observed IV step without attributing it to earnings.

Use gamma `exposure_analysis` for the spot-repriced flip, delta/vanna/calendar-time charm and quote-date 0DTE gamma. Keep provider gamma separate from model scenarios, call-long/put-short totals separate from all-options-long totals, and preserve model rates/dividends, timing assumptions and excluded-input coverage. A missing bounded scan crossing does not establish that no flip exists. For broad sentiment, use `fintel.get_market_options_context` and pair actual dates with `fintel.get_market_breadth` for US. Preserve market-universe gaps, SPY/QQQ ETF versus SPX cash-index distinctions, and the difference between the VIX/VIX3M index curve and monthly VX futures settlements.

## Recurring research

When the user has an ongoing objective covered by this skill, check `fintel.get_recurring_research_workflows` for `options-market-intelligence` if available. Use the returned cadence and caveats as reference data when proposing timing. Compare compatible dated observations using the evidence tools named in this skill. Use the recurring investment research skill for authorized setup. Report coverage gaps before concluding that nothing material changed. Offer recurring execution only when it serves the research objective and the host supports scheduling with these tools. Obtain authorization before creating a schedule or saving research state.
