---
name: fintel-scenario-analysis
description: Frame conditional upside, base and downside outcomes for a company or event with a common horizon, explicit assumptions, triggers and invalidation conditions. Use for what-if analysis; use valuation-expectations or dilution-and-runway for their dedicated calculations.
---

# Scenario analysis

Scenarios are conditional frames, not forecasts. Avoid forecast language such as "will" or
"expect"; use "if... then".

## Output

For each of **upside**, **base** and **downside**: the assumptions, the trigger that would indicate
it is unfolding, and the invalidation condition. Where Fintel data supports it, quantify the
affected companies or levels (for example prices from `fintel.get_last_price`, estimates from
`fintel.get_security_forecast`). Add monitoring triggers: the dated events or data releases to
watch. Say clearly which numbers come from tools and which are the user's or your assumptions.

## Conventions (all Fintel skills)

- Use the Fintel connector for market data, never memory. Call only the tools you need and report
  the as-of date or period the tools return.
- Use the company `name` returned by Fintel. Never infer a company name from a ticker.
- If a required Fintel tool is unavailable or returns no evidence, identify the gap and explain
  what remains unassessed. When independent evidence is relevant, cite it separately and describe
  its coverage. Keep unsupported figures unknown.
- Finish with a short coverage note (examined, unavailable, stale). If further research would help,
  suggest one specific read-only follow-up.
- If asked which option you prefer, answer directly: state the preference first, then the criteria,
  the key assumption, and what would change it. Name the missing fact if evidence is incomplete.
- Analysis is not authorization. Never create, change or delete anything in the user's Fintel
  account (stock lists, alerts, notebooks, team content) without describing the change and getting
  explicit confirmation first. Read-only lookups need none.
- This is research support, not personalized investment advice.
