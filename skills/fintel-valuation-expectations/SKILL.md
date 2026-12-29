---
name: fintel-valuation-expectations
description: Calculate revenue growth implied by a stock's valuation under explicit terminal-multiple, horizon and discount assumptions. Use for reverse valuation rather than a price target or a full DCF.
---

# Valuation expectations

Provide research support only. Do not provide personalized investment advice.

Use Fintel's authenticated MCP connector and inspect the live tool catalog and entitlement results. Resolve the listing with `fintel.search_securities` first, then reuse the returned country, symbol and company name. Ask for clarification if identity is ambiguous. This is public, read-only research; private account reads and mutations are unnecessary.

Required evidence failures must remain explicit coverage gaps. Empty data does not establish a positive or negative signal. Preserve source dates, units, currencies, missing values and truncation metadata. Cite material observations, distinguish facts from interpretation and assumptions, and write in the user's language. End with a concise coverage note and a relevant next verification step. Do not replace missing Fintel observations with model memory.

Required workflow (do not skip these steps even if you can reproduce the arithmetic):

1. Retrieve `fintel.get_security_data_point` with `key` set to `ev` and `key` set to `MarketCap` for the resolved listing. Preserve each value's currency, scale, provider source and date semantics. `as_of_date` may be a dispatcher calculation/cache date; it is not automatically a quote observation date. A profile's market capitalization is a separate observation and is not a synchronized substitute. If `valuation_validation` in the response's `meta` section reports `inconsistent` or `insufficient_evidence`, respect the withheld value and explain the returned reason; do not reconstruct an approved valuation from its diagnostic components. `arithmetically_consistent` establishes arithmetic only.
2. Retrieve `fintel.get_security_financial_statement` with `kind` set to `income` and `period` set to `ttm`. Select the newest returned observation containing positive `Revenue` and its currency. If TTM is unavailable, request `period` set to `annual` and explicitly label that alternative and its period end. Never use an undated `Revenue` data point or derive revenue by dividing EV by `EvToRevenue`: agreement between related metrics is not independent validation. Do not silently use quarterly revenue or multiply it by four.
3. Reconcile valuation inputs before calculating. EV differs from equity market capitalization because of debt, minority interest, preferred equity and cash; a difference alone is not an error. For a discrepancy needing explanation, retrieve the exact keys `Debt`, `MinorityInterest`, `PreferredStockValueOutstanding` and `CashAndEquivalents` with `fintel.get_security_data_point`. Check EV against market cap plus debt, minority interest and preferred equity minus cash, preserving available component dates, units and currencies. Never treat missing components as zero, infer a debt/cash adjustment from the residual, or silently mix incompatible snapshots. A profile mismatch may reflect a different source/date; establish that from returned evidence rather than assuming it.
4. If revenue has no supported annual/TTM basis, currencies/scales cannot be aligned, or a material valuation discrepancy remains unresolved, stop with an insufficient-evidence explanation and the specific missing observations. Do not lead with numerical implied growth and bury the issue in a qualification. If the market observation date is unverified, do not call the result a current valuation. Offer an explicitly hypothetical calculation only as a separate user choice, with accepted inputs.
5. For supported inputs, call `fintel.calculate_research_scenario` with `kind` set to `reverse_valuation`, `currency`, `enterpriseValue`, `revenue`, `terminalRevenueMultiple`, integer `years` from 1 to 30 and fractional `discountRate` from 0 to 1. Call it separately for each requested sensitivity case. Use the returned required terminal revenue and CAGR, not standalone mental arithmetic. If the calculator is unavailable, report the gap instead of presenting a completed workflow. Years, discount and multiple are explicit user assumptions or clearly labeled illustrative assumptions. Negative EV or nonpositive revenue is outside the domain.

When the user asks for an observed risk-free input, discover the appropriate series with
`fintel.list_macro_series` and inspect `fintel.get_macro_series` before reading
`fintel.get_macro_observations` with source and series_id (for example fred / DGS10). Use the actual
observation date and returned native percent / rate_decimal units; match currency, tenor and
nominal/real basis. An end_date is an economic-date cutoff over latest retained revisions, not a
historical public-knowledge vintage. Respect missing cells and collection/freshness warnings, and
cite the original source and FRED. A Treasury yield is one risk-free proxy, not the calculator's
full discountRate or WACC. Keep ERP, beta, debt cost, tax, capital weights and all DCF cash-flow /
terminal assumptions explicit; do not silently replace the accepted discount assumption.

Show a compact input table with value, currency/scale, source, effective/observation date and revenue period basis/end. Distinguish the retrieval date from the observation dates. Cite the statement and calculator results as well as valuation metrics so the reader can verify that the required workflow ran.

Explain inputs, implied expectations, sensitivity, sourced comparison, limitations and coverage. The model discounts terminal revenue-multiple value only and excludes interim cash flows, margins and future dilution. It is not a full DCF, fair-value estimate or unique market forecast. Do not invent numerical effects for excluded factors.

Example: “What revenue growth does ABC's current valuation require?”

For an additional cross-currency valuation input, use `fintel.get_fx_rates` when available. Set `as_of` to the input's valuation date and preserve the original currency, requested date, actual rate date and quote direction. Carry through any FX evidence already returned by Fintel's peer or valuation tools. Leave a conversion unavailable when retained FX is missing.

## Evidence and conclusions

Define the requested security/universe, horizon and benchmark; state unspecified or not
applicable rather than inventing them. Validate observation dates, units, financial periods,
coverage and conflicting sources before combining evidence. Show formulas, input lineage and
explicit assumptions for calculations. Keep observations, inferred signals and scenarios separate.
Return a conclusion with contrary evidence, unresolved questions and what would change the
assessment. Save or monitor only when requested, through the existing authorization and
confirmation controls; a research request does not authorize persistent changes.

For latest retained US filing evidence, set `source` to `sec` on
`fintel.get_security_financial_statement`; the default provider source can lag filings. SEC supports
annual/quarterly statements and TTM additive income/cash_flow, with per-metric filing and revision
evidence. Do not add balances, EPS or weighted shares, mix source cohorts, or fill withheld values
from another source. Preserve fiscal periods, currencies and ratio units: margins are fractions,
cash-dividend coverage is a multiple. Use only reconciled contiguous quarters for TTM; missing
revision proof remains unavailable. Provider-typed standalone quarters do not need adjacent-quarter
subtraction; unverified duration values in `reportedValues` cannot support quarter/runway calculations.

Market-cap/EV evidence may retain an older baseline while new share/filing evidence is pending.
Preserve `availability_fallback` in the filing provenance section and the original effective date; do not call the
baseline a newly verified quote. For a full DCF requested separately, discover the calculator's
`discounted_cash_flow` schema and require explicit compatible FCFF forecasts, discount/terminal
rates, claims and shares. A Treasury proxy or total ERP alone is not WACC.

## Recurring research

When the user has an ongoing objective covered by this skill, check `fintel.get_recurring_research_workflows` for `valuation-opportunity-monitor` if available. Use the returned cadence and caveats as reference data when proposing timing. Compare compatible dated observations using the evidence tools named in this skill. Use the recurring investment research skill for authorized setup. Report coverage gaps before concluding that nothing material changed. Offer recurring execution only when it serves the research objective and the host supports scheduling with these tools. Obtain authorization before creating a schedule or saving research state.

For management assumptions behind forecasts, follow fintel-sec-filing-research when available. Use structured tools first for metrics. For disclosure claims, locate the filing or exhibit and verify the wording with fintel.get_sec_filing_section. Cite the dated SEC document and section. Flag gaps in partial coverage.
