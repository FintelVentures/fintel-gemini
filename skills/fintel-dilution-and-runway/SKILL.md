---
name: fintel-dilution-and-runway
description: Assess cash runway, funding needs and possible dilution before company milestones using dated financial statements and explicit burn scenarios. Use for liquidity research rather than a generic cash balance lookup.
---

# Dilution and runway

Provide research support only. Do not provide personalized investment advice.

Use Fintel's authenticated MCP connector and inspect the live tool catalog and entitlement results. Resolve the listing with `fintel.search_securities` first, then reuse the returned country, symbol and company name. Ask for clarification if identity is ambiguous. This is public, read-only research; private account reads and mutations are unnecessary.

Required evidence failures must remain explicit coverage gaps. Empty data does not establish a positive or negative signal. Preserve source dates, units, currencies, missing values and truncation metadata. Cite material observations, distinguish facts from interpretation and assumptions, and write in the user's language. End with a concise coverage note and a relevant next verification step. Do not replace missing Fintel observations with model memory.

Call `fintel.get_security_financial_statement` for matching `balance` and `cash_flow` periods and `fintel.get_security_data_point` for `CommonSharesOutstanding`. Preserve currency, scale, financial dates and annual/quarterly/TTM basis; cumulative YTD cash flow is not a standalone quarter.

Use `fintel.calculate_research_scenario` with `kind` set to `cash_runway`, `currency`, `cash`, `restrictedCash`, `committedOutflows`, `operatingCashFlow`, positive-spending `capex` and `periodMonths`. Omit missing inputs so it returns `insufficient_evidence`; never silently assume absent commitments or restricted cash are zero. Report available cash, historical burn, runway and burn sensitivities only when supported. Non-burning periods do not imply infinite runway.

Explain liquidity, burn, runway, dilution, milestones and coverage. Distinguish shelves/ATMs from executed raises, basic from fully diluted shares and contingent exercises from cash received. Debt access, future financing and warrant terms require evidence, not presumed availability.

Example: “Can ABC fund operations through its next milestone without dilution?”

For latest retained US filing evidence, set `source` to `sec` on
`fintel.get_security_financial_statement`; the default provider source can lag filings. SEC supports
annual/quarterly statements and TTM additive income/cash_flow, with per-metric filing and revision
evidence. Do not add balances, EPS or weighted shares, mix source cohorts, or fill withheld values
from another source. Preserve fiscal periods, currencies and ratio units: margins are fractions,
cash-dividend coverage is a multiple. Use only reconciled contiguous quarters for TTM; missing
revision proof remains unavailable. Provider-typed standalone quarters do not need adjacent-quarter
subtraction; unverified duration values in `reportedValues` cannot support quarter/runway calculations.

## Recurring research

When the user has an ongoing objective covered by this skill, check `fintel.get_recurring_research_workflows` for `financial-quality-deterioration-monitor` if available. Use the returned cadence and caveats as reference data when proposing timing. Compare compatible dated observations using the evidence tools named in this skill. Use the recurring investment research skill for authorized setup. Report coverage gaps before concluding that nothing material changed. Offer recurring execution only when it serves the research objective and the host supports scheduling with these tools. Obtain authorization before creating a schedule or saving research state.

For ATM capacity, completed sales and warrant exercise terms, follow fintel-sec-filing-research when available. Use structured tools first for metrics. For disclosure claims, locate the filing or exhibit and verify the wording with fintel.get_sec_filing_section. Cite the dated SEC document and section. Flag gaps in partial coverage.
