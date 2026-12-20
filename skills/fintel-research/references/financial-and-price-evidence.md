# Financial statements, valuation and price evidence

Use `fintel.get_security_financial_statement` for a resolved listing. Set `kind` to `income`,
`balance` or `cash_flow` and specify the period. The default source is `capital_iq`. Set
`source` to `sec` for retained US filing evidence. Keep sources and filing providers separate. Leave
withheld SEC metrics unavailable. The tool defaults to four period summaries. Set `include_evidence` to true with a
small `limit` when the question requires per-metric filing and derivation receipts.

SEC supports annual/quarterly statements and TTM additive income/cash-flow projections. Inspect
per-metric evidence, missing/conflicting lines, filing cohorts and revision reconciliation.
Quarters follow observed fiscal boundaries; compatible YTD subtraction needs the returned
same-filing proof. When present, `asFiledDifferences` shows fiscal Q4 estimates calculated from
the original annual 10-K and nine-month 10-Q. A Q4 estimate can also appear in `values` with
the `as_filed_q4_estimate_revision_unverified` metric warning when both originals agree with the
selected facts. For cumulative SEC cash flow from the fiscal year start, set `period` to
`ytd`, `source` to `sec`, and `kind` to `cash_flow`. Standalone cash-flow estimates can appear in `values`
with the `as_filed_cash_flow_estimate_revision_unverified` warning. Cite both filings and keep
these estimates out of free cash flow, ratios and TTM.
`revenue_reported_net_of_interest_expense` identifies revenue on that reported basis. Preserve
the basis when comparing issuers. SEC TTM at a fiscal year-end uses
reported annual flows. At an interim end, it can use the preceding 10-K as filed plus the change
between comparable YTD values from one 10-Q. Preserve the evidence warning about revisions to
the annual base. Four contiguous reconciled quarters can also support an interim result.
FCF is CFO minus reported PP&E payments, preserving signs. Returned margins are
fractions and dividend coverage is a multiple; use positive denominators, compatible currencies
and joint revision evidence. A withheld ratio remains unavailable. Company Facts lacks original
XBRL contexts/dimensions and does not reconstruct historical public knowledge.

For `capital_iq`, preserve `audit` in the response metadata, typed periods and warnings. Provider standalone quarters
can be used without subtracting adjacent quarters. Unverified duration values in `reportedValues`
are withheld from standardized values and cannot support quarter comparisons or runway.
Balance-sheet instants remain distinct from cash-flow durations. Retrieval time is not publication.

`fintel.get_sec_financial_facts` takes an issuer CIK and optional exact taxonomy/concept/unit,
accession and period filters. Obtain the CIK from returned identity evidence, never guess it.
These are unmapped reported observations, not canonical statements. Follow `next_args` in the response metadata to
retain the capture and source ordinal. `known_at` requires both collection and index publication
by cutoff; latest indexed capture may precede a newer unindexed collection. Preserve that warning.
Explicit capture IDs stay pinned. Retention cutoffs are not historical public-availability claims.

For market cap/EV use `fintel.get_security_data_point` with exact dictionary keys. Preserve exact
values, financial/quote dates and `filing_provenance`, including share/ADR/FX evidence and
`availability_fallback`. A retained baseline awaiting evidence retains its original effective
date; it is not a newly verified quote or a current market cap. Null values and failed valuation
validation must not be reconstructed from diagnostic components. These estimates are not certified
for publication-time backtests. For a calculation audit, inspect `calculation_provenance` in the response metadata
and `calculation_provenance_status` in the response metadata when returned. Preserve exact decimal values and the
selected source references. If replay is restricted, explain `restriction_message` in the response metadata and
any disclosed `restricted_inputs`; leave restricted operands unknown.

`fintel.get_last_price` returns a retained trade or EOD fallback, not a feed heartbeat. Preserve
`is_eod_fallback`, `as_of`, `as_of_date`, `freshness_class` and `freshness_status`. A retained trade
is stale after seven UTC calendar days or when its market date precedes a newer traded close.
An EOD close is stale after four UTC calendar days. Missing or future-dated observations are
unavailable. For EOD fallback, report the closing date and leave the trade timestamp unknown.
Use `freshness_status` in the response metadata for freshness. For close
comparisons use `last_eod_close` with `last_eod_close_date`, or date-matched bars. `previous_close`
is strictly before the retained trade's market date (or fallback date), not necessarily the newest
EOD bar. Range and volume can be unavailable when the retained trade predates newer bars; never
combine dates silently. A requested session does not establish an observed session.

For DCF, set `kind` to `discounted_cash_flow` in `fintel.calculate_research_scenario` and supply
`currency`, `forecastCashFlows`, `discountRate`, `terminalGrowthRate`, `netDebt`, `otherClaims`
and `sharesOutstanding`. Follow live constraints: annual year-end unlevered FCFF, matching scales,
positive terminal cash flow and discount rate above terminal growth. CFO minus capex is not
automatically FCFF. Forecasts and discount rates are assumptions, not observed facts; explicit zero
claims differ from omitted claims. There is no automatic forecast construction or FX conversion.

Evaluation cases:
- SEC TTM has one unreconciled quarter: report missing evidence; keep amounts from different filing cohorts separate and never add EPS across periods.
- A market cap carries a retained baseline: retain its original date and pending-evidence status.
- EOD fallback after a missing trade: show the closing date and returned freshness, with no trade timestamp.
- Screen price differs from a retained trade: compare date-matched daily closes before alleging an error.
