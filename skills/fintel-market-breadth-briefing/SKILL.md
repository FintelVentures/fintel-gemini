---
name: fintel-market-breadth-briefing
description: Assess how broadly a country market advanced or declined, compare participation across markets or sessions, and examine sector, exchange or technical breadth. Use for market-wide participation; use technical analysis for a single listing.
---

# Market breadth briefing

Provide research support only. Do not provide personalized investment advice.

1. Identify the requested markets, dates and breakdowns. Use the latest retained observation for an undated single-market request and the latest common retained date for an undated comparison. Ask which market only if the request is ambiguous.
2. Discover country baskets with `fintel.list_market_breadth`. Use its returned country codes and follow `next_page` in the response's `meta` section as needed. Call `fintel.get_market_breadth` for each selected country. Set both date bounds to the same YYYY-MM-DD date for an exact observation. For history, request a bounded range, set a suitable limit and follow `next_args` in the response's `meta` section as returned. Use `include_breakdowns` set to `false` when country totals and market technicals answer the question.
3. For a latest-common-date comparison, start with each basket's latest published date. If the dates differ, use the earliest of those dates as the upper bound, then match actual returned observation dates within a bounded lookback. If there is no overlap, report the available dates and leave the comparison unresolved.
4. Lead with the direction and breadth of participation for the returned date. Give advance, decline and unchanged counts, comparable versus resolved members and coverage. Advance percent is `100 × advance_count / comparable_count`; coverage is `100 × comparable_count / resolved_member_count`. Keep unchanged listings in the comparable denominator. Whole-percent decimal strings represent percentages. Report breadth as participation, separate from index returns.
5. For a sector, exchange or stored public-index breakdown, show the named group's counts, date and coverage. Exchange groups with fewer than five resolved members are omitted. Preserve returned UNKNOWN sectors. Public-index breakdowns represent the retained country subset. For 20-, 50- or 200-session moving-average participation, highs/lows and share-volume breadth, use each field's eligibility denominator and status. Leave null analytics unavailable.
6. Give the published observation date and note any later insufficient attempt, low coverage, missing prices or stale observation. Keep operational metadata separate from the requested date window. Publication status reflects the calculator's guardrails. Historical observations can incorporate revisions and current classification assignments.

For trends, compare matched dates and check changing coverage and membership before interpreting a shift. Preserve the basket and source warnings. A zero-valued metric is a result; an empty date range is a coverage gap.

## Recurring research

When the user has an ongoing objective covered by this skill, check `fintel.get_recurring_research_workflows` for `sector-rotation-monitor`, `market-breadth-monitor` if available. Use the returned cadence and caveats as reference data when proposing timing. Compare compatible dated observations using the evidence tools named in this skill. Use the recurring investment research skill for authorized setup. Report coverage gaps before concluding that nothing material changed. Offer recurring execution only when it serves the research objective and the host supports scheduling with these tools. Obtain authorization before creating a schedule or saving research state.
