---
name: fintel-earnings-quality-review
description: Assess whether a company's reported profits translate into operating cash and free cash flow using comparable financial statements and deterministic ratios. Use for earnings quality rather than a beat/miss recap or unsupported accounting allegations.
---

Provide research support only. Do not provide personalized investment advice.

Use Fintel’s authenticated MCP tools for this public-data research workflow. Inspect tool availability and entitlement results before analysis. If required tools fail or are unavailable, explain the missing coverage; do not replace them with model memory. Successful empty results support only limited coverage claims. Use public research tools for this task; private account reads and mutations are unnecessary.

Resolve the listing with `fintel.search_securities`. Call `fintel.get_security_financial_statement` separately with `kind` set to `income`, `kind` set to `cash_flow` and `kind` set to `balance`. Choose matching annual, quarterly or TTM periods.

For arithmetic use `fintel.calculate_research_scenario` with `kind` set to `earnings_quality`, `currency`, `revenue`, `netIncome`, `operatingCashFlow` and positive-spending `capex`. Omit missing inputs; the calculator returns `insufficient_evidence`. Use its results for FCF, cash conversion and margins.

Explain profitability, cash conversion, capital spending, contradictory evidence and next verification. Align dates, currency, units and accounting basis before comparisons. Cumulative YTD is not a standalone quarter. Nonpositive profit/revenue denominators cannot support reassuring ratio interpretations.

Basic statements do not contain a full receivables/inventory or exceptional-item breakdown. Accounting explanations need cited evidence; cash divergence alone does not establish fraud. The legacy Piotroski score is not a substitute for verified observations.

Example: “Are US:ABC’s reported profits translating into cash?”

Write in the user’s language. Cite material observations with their source dates and clearly identify missing metadata.

For latest retained US filing evidence, set `source` to `sec` on
`fintel.get_security_financial_statement`; the default provider source can lag filings. SEC supports
annual/quarterly statements and TTM additive income/cash_flow, with per-metric filing and revision
evidence. Do not add balances, EPS or weighted shares, mix source cohorts, or fill withheld values
from another source. Preserve fiscal periods, currencies and ratio units: margins are fractions,
cash-dividend coverage is a multiple. Use only reconciled contiguous quarters for TTM; missing
revision proof remains unavailable. Provider-typed standalone quarters do not need adjacent-quarter
subtraction; unverified duration values in `reportedValues` cannot support quarter/runway calculations.

## Recurring research

When the user has an ongoing objective covered by this skill, check `fintel.get_recurring_research_workflows` for `portfolio-health-monitor`, `financial-quality-deterioration-monitor` if available. Use the returned cadence and caveats as reference data when proposing timing. Compare compatible dated observations using the evidence tools named in this skill. Use the recurring investment research skill for authorized setup. Report coverage gaps before concluding that nothing material changed. Offer recurring execution only when it serves the research objective and the host supports scheduling with these tools. Obtain authorization before creating a schedule or saving research state.

For non-GAAP reconciliations and accounting policy changes, follow fintel-sec-filing-research when available. Use structured tools first for metrics. For disclosure claims, locate the filing or exhibit and verify the wording with fintel.get_sec_filing_section. Cite the dated SEC document and section. Flag gaps in partial coverage.
