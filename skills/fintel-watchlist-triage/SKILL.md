---
name: fintel-watchlist-triage
description: Review a signed-in user's Fintel stock list using list-level filings, insider and ownership evidence to prioritize names for investigation or monitoring. Use for private watchlist triage; this does not edit lists or review a public manager portfolio.
---

# Watchlist triage

Requires the user's signed-in Fintel account.

1. List the available lists with `fintel.list_stock_lists`, then read the chosen one with
   `fintel.get_stock_list` and `fintel.list_stock_list_items`. Confirm which list if several match.
2. Apply the same evidence funnel to every security using the account's live tool catalog.
   When exposed, use `fintel.get_stock_list_filings`, `fintel.get_stock_list_insiders` and
   `fintel.get_stock_list_owners`. Report any unavailable evidence before assigning priorities.
3. Classify each item as **investigate now**, **monitor** or **no material change**, with the
   reason and the evidence date. Reserve **no material change** for examined evidence. Mark
   items with insufficient evidence as unassessed.

Triage is read-only. Adding or removing list items is a change: describe it and get confirmation.
Do not use broad outside web search for this workflow.

## Optional US options activity

For a requested options watchlist check, use `fintel.get_security_options_activity` on shortlisted US names. Prioritize unusual historical volume with sufficient observations for follow-up. A missing observation cannot lower a name’s priority. Do not send list metadata.

Use available tools only. Cite the actual Cboe session. Daily volume cannot establish trade direction. Only cite subsequent open interest for matched contracts within the research cutoff. Flag partial coverage and preserve missing values.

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

## Recurring research

When the user has an ongoing objective covered by this skill, check `fintel.get_recurring_research_workflows` for `watchlist-intelligence` if available. Use the returned cadence and caveats as reference data when proposing timing. Compare compatible dated observations using the evidence tools named in this skill. Use the recurring investment research skill for authorized setup. Report coverage gaps before concluding that nothing material changed. Offer recurring execution only when it serves the research objective and the host supports scheduling with these tools. Obtain authorization before creating a schedule or saving research state.
