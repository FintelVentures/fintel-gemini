---
name: fintel-fund-holdings-review
description: Review a resolved ETF or supported fund's disclosed NPORT holdings, concentrations, asset/country/currency allocations and reported flows. Use for public fund composition; bounded delayed holdings cannot establish full overlap or live exposure.
---

Provide research support only. Do not provide personalized investment advice.

Use Fintel’s authenticated MCP tools for this public-data research workflow. Inspect tool availability and entitlement results before analysis. If required tools fail or are unavailable, explain the missing coverage; do not replace them with model memory. Successful empty results support only limited coverage claims. Use public research tools for this task; private account reads and mutations are unnecessary.

Resolve the fund listing with `fintel.search_securities`, then call `fintel.get_fund_holdings_snapshot` with its returned country/symbol and optional `limit` (1..100, default 20).

Explain fund/series identity, report period, filing date, top disclosed holdings, concentration, asset/instrument/country/currency allocations and reported flows. Use full-filing allocation aggregates for totals. Top holdings are a bounded excerpt and cannot establish complete overlap or the absence of a position.

NPORT reports are delayed. Native amendments are not ingested; disclose this limitation. Ambiguous or unsupported funds return unavailable coverage. Preserve nulls and unclassified allocation labels. Market-value allocations do not establish net derivatives exposure. Flows use SEC month numbers within the filing’s three-month window, not retrieval months. Do not infer missing dates, full holdings or share-class identity.

Coverage requires a supported US listing and an ingested public native N-PORT filing identified by
a resolved class ticker, an unambiguous legacy owner, or the SEC registrant of an eligible
standalone ETF trust. Try US:VTI for an ETF or US:ABAEX for a mutual fund with `limit` set to `3`.

Write in the user’s language. Cite material observations with their source dates and clearly identify missing metadata.

## Recurring research

When the user has an ongoing objective covered by this skill, check `fintel.get_recurring_research_workflows` for `fund-holdings-monitor` if available. Use the returned cadence and caveats as reference data when proposing timing. Compare compatible dated observations using the evidence tools named in this skill. Use the recurring investment research skill for authorized setup. Report coverage gaps before concluding that nothing material changed. Offer recurring execution only when it serves the research objective and the host supports scheduling with these tools. Obtain authorization before creating a schedule or saving research state.
