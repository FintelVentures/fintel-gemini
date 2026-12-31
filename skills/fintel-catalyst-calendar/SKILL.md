---
name: fintel-catalyst-calendar
description: Build a dated calendar of upcoming earnings, dividends and supported biotech events for one company, preserving estimated windows and coverage gaps. Use for timing; use earnings-preview or biotech-event-due-diligence for deeper event analysis.
---

# Catalyst calendar

Resolve one security, then require its canonical calendars:
`fintel.get_security_earnings_calendar` and `fintel.get_security_dividend_calendar`. Biotech names
may also have `fintel.get_security_biotech_catalysts`; use returned published IDs with
`fintel.get_biotech_catalyst` when event details matter. Use biotech-event-due-diligence for trial analysis.

## Output

A dated list, soonest first, each item with the event, the date, whether the date is confirmed or
estimated, and why it matters. Preserve date uncertainty; never present an estimated date as firm.
Rank by likely relevance and note anything you could not check. For dividends, preserve the
listing identity, ex-date, amount and currency when returned. A dividend amount, projected
annual payout and yield each represent a different measure.

## Optional US options activity

For a specific US catalyst where positioning matters, use `fintel.get_security_options_activity` on the relevant listing. Preserve the observation date and expiry bucket. Verify event timing independently. Volume alone cannot confirm an event or isolate its impact.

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

When the user has an ongoing objective covered by this skill, check `fintel.get_recurring_research_workflows` for `earnings-intelligence` if available. Use the returned cadence and caveats as reference data when proposing timing. Compare compatible dated observations using the evidence tools named in this skill. Use the recurring investment research skill for authorized setup. Report coverage gaps before concluding that nothing material changed. Offer recurring execution only when it serves the research objective and the host supports scheduling with these tools. Obtain authorization before creating a schedule or saving research state.
