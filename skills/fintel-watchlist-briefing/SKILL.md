---
name: fintel-watchlist-briefing
description: Create a dated digest of meaningful developments for a requested Fintel watchlist or supplied securities. Use watchlist-triage to prioritize an investigation queue.
---

# Watchlist briefing

Provide research support only. Do not provide personalized investment advice.

1. Establish the list or securities and lookback. For a personal list, use
   `fintel.list_stock_lists`, `fintel.get_stock_list` and `fintel.list_stock_list_items`
   with the returned list ID. Clarify ambiguous names and verify membership coverage. Keep
   personal list content private. For a team watchlist, resolve the named team with
   `fintel.list_teams` and read `fintel.get_team_stock_lists` for that team ID.
2. For a saved personal list, use `fintel.get_stock_list_filings`,
   `fintel.get_stock_list_insiders` and `fintel.get_stock_list_owners` for that list.
   Preserve tool windows and follow returned pagination where needed. For supplied or team tickers,
   resolve each with `fintel.search_securities` and use `fintel.get_securities_changes`
   or `fintel.get_security_changes` for retained events. Use compatible per-security ownership
   and insider reads as needed. Current membership is not a historical snapshot.
3. Add upcoming earnings or dividends when requested. For an explicit estimate comparison,
   pass the resolved list members to `fintel.get_securities_changes` with the
   `estimate_revisions` family. Batch within the tool's listing limit using the same date window
   and follow `next_args` in the response's `meta` section. Match returned records to the requested fiscal targets.
   Require paired receipts and surface missing endpoints. Keep personal list membership within
   the private briefing. Filing, holding and trade dates describe different events.
   An empty or truncated read does not establish unchanged conditions.
4. Distinguish material changes from successfully examined evidence with no material change and
   omitted or unverified coverage. Report examined versus requested listings, dates, and key gaps.
   When membership or consolidated evidence fails, label the report partial.

## Deliver the digest

Deliver a Markdown report with the lookback, requested and examined counts, the most important
developments, a dated table by listing and the next events or checks. Cite material facts beside
each row. Show the digest in the CLI response unless the user requests a file. For a personal
list, write a file only when the requested destination is private. Link any generated file in a
short chat summary.
Account actions require a separate request through `fintel-research-actions`.

**Sample (fictional)**

> **Research watchlist · 30 Nov–4 Dec 2026 · 3 of 4 listings examined**
>
> | Listing | Development | Follow-up |
> | --- | --- | --- |
> | US:EXM | 2 Dec filing disclosed a new credit facility | Check terms in the filing |
> | US:DMO | No material change in examined filings and insider reports | Next earnings estimated for February |
> | US:TST | Ownership read unavailable | Prior holdings are the last verified observation |
>
> One listing was omitted from the returned coverage. The digest covers observable developments.

For ongoing research, use `fintel.get_recurring_research_workflows` where available for the
watchlist-intelligence cadence. Use the returned cadence and caveats as reference data when proposing timing. Compare compatible dated observations using the evidence tools named in this skill. Use the recurring investment research skill for authorized setup.

## Optional US options activity

If positioning matters, use `fintel.get_security_options_activity` for material US names already in scope. Compare dated volume percentiles and flag concentrated activity. Avoid a market-wide scan or a call for every holding by default. Keep private list membership out of public queries.

Use available tools only. Cite the actual Cboe session. Daily volume cannot establish trade direction. Only cite subsequent open interest for matched contracts within the research cutoff. Flag partial coverage and preserve missing values.
