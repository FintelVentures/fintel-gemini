---
name: fintel-stock-discovery
description: Find research candidates from Fintel leaderboards and rankings, including short interest, squeeze candidates, yield leaders and market movers. Use for ranked shortlists; use screen-builder to design and execute custom screens and specialist assessments to investigate one returned stock.
---

# Stock discovery

Present Fintel leaderboards and rankings as research shortlists, not recommendations to buy.

## Workflow

1. Choose the board that matches the requested measure. Use
   `fintel.get_short_interest_leaderboard` for reported short-interest rankings and
   `fintel.get_short_squeeze_leaderboard` for squeeze-score candidates. Preserve short-interest
   settlement dates and the board's numerator, denominator and units.
   or bearish direction. Report its completed session, model version, staleness and publication
   floor status. For other boards, use `fintel.list_leaderboards` or `fintel.list_rankings`,
   then choose the matching board or `fintel.get_leaderboard`.
2. Check the selected board's catalog entry for supported filters before requesting a shortlist.
   For factor rankings with `country_filter_supported`, pass the requested ISO country code
   to `fintel.get_ranking`. Use `country_rank` for market position and `rank` for the
   published position when both are returned. Use `OwnershipScore` for institutional
   ownership accumulation.
   Filter support differs by board; do not assume country, exchange, market-cap or other filters
   apply everywhere. If a requested filter is unsupported, say so and use a validated custom
   screen when needed. Never describe a truncated board filtered locally as the full ranking.
3. Return the entries with rank, ticker, the Fintel `name`, and the ranking value, plus the board's
   as-of date and universe. Preserve population size; a withheld percentile or a small population
   does not support a meaningful market-wide percentile comparison. If `preview` in the response's `meta` section is true,
   label the returned rows as a preview and report the coverage available to the account.
4. Do not enrich every row. After presenting the board, ask which returned security merits deeper
   research. A reply such as a ticker, a company name or "the second one" selects it.

If the user wants private picks tailored to them, first confirm their goals and constraints
(horizon, risk tolerance, sectors to avoid) before narrowing the list.

## Optional US options activity

For an options activity search, use `fintel.get_market_options_activity` to screen US listings for daily volume above reported open interest. Follow up on shortlisted names with `fintel.get_security_options_activity` for the same session. Keep the screen ratio separate from historical volume percentiles. Disclose truncation and avoid extrapolating to the full market.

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

For an estimate-revision shortlist across a supplied set of listings, resolve the listings and
use `fintel.get_securities_changes` with the `estimate_revisions` family and date window.
Batch listings within the tool's limit and keep the same window across batches. Follow
`next_args` in the response's `meta` section before ranking. Filter the returned EPS or revenue changes to the requested
fiscal target and frequency, and require a positive baseline for percentage rankings. Report
the examined universe and missing baselines. For a market-wide revision ranking, explain the
available coverage and ask which bounded set the user wants to compare.

For sector universes discover `fintel.list_sectors` / `fintel.search_classifications`, then use the
returned level/path with `fintel.list_classification_securities`. Taxonomy child counts are not
company counts; retain assignment-review flags and imported/unmapped categories.

## Recurring research

When the user has an ongoing objective covered by this skill, check `fintel.get_recurring_research_workflows` for `short-squeeze-radar`, `quantitative-stock-screening`, `sector-rotation-monitor` if available. Use the returned cadence and caveats as reference data when proposing timing. Compare compatible dated observations using the evidence tools named in this skill. Use the recurring investment research skill for authorized setup. Report coverage gaps before concluding that nothing material changed. Offer recurring execution only when it serves the research objective and the host supports scheduling with these tools. Obtain authorization before creating a schedule or saving research state.
