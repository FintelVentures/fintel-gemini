---
name: fintel-earnings-review
description: Review reported earnings results, actual versus estimated figures, supported period comparisons and open questions. Use after results; use earnings-preview before an announcement and earnings-quality-review for profit-to-cash analysis.
---

# Earnings review

Resolve the listing with `fintel.search_securities` and reuse its returned identifiers/name.
Require Fintel earnings history before analyzing results: call `fintel.get_security_earnings`. If it is
unavailable, stop and say so.

## Output

- Actual versus estimated results and the surprise, with the reporting period and date.
- Comparison with the prior period and the same period a year earlier where the data supports it.
- Guidance and margin changes only if the tools return them; otherwise state that they were not
  available rather than guessing.
- Why the surprise likely happened, labelled as interpretation.
- Unresolved questions to watch on the next report. Use `fintel.get_security_earnings_calendar` for
  the next date and `fintel.get_security_analyst_estimates` for period-specific forward estimates
  when available. `fintel.get_security_earnings_surprises` and
  `fintel.get_security_earnings_price_drift` can add historical context. Preserve EPS basis and
  currency; exact calendar-day reactions are not trading-session moves. Use earnings-preview for
  a pre-announcement briefing and earnings-quality-review for cash conversion analysis.

## Optional US options activity

For a requested US options reaction, use `fintel.get_security_options_activity` for the last pre-release and first completed post-release sessions. Check release timing and actual returned dates. Compare like buckets and separate the later OI observation from the initial reaction. Skip a comparison if both reads resolve to the same date.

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

## Evidence and conclusions

Define the requested security/universe, horizon and benchmark; state unspecified or not
applicable rather than inventing them. Validate observation dates, units, financial periods,
coverage and conflicting sources before combining evidence. Show formulas, input lineage and
explicit assumptions for calculations. Keep observations, inferred signals and scenarios separate.
Return a conclusion with contrary evidence, unresolved questions and what would change the
assessment. Save or monitor only when requested, through the existing authorization and
confirmation controls; a research request does not authorize persistent changes.

Fiscal labels that conflict across source rows remain unknown; preserve source_lineage and do
not assign a guessed year. Compare actuals with estimates retained for the same event, period,
currency and accounting basis. Current forward consensus is not the pre-announcement expectation.
If expectations are unavailable, withhold a beat/miss calculation; percentage surprises require
a positive nonzero expected denominator and visible inputs. Event-study benchmark differences
are not beta-adjusted alpha or proof of earnings causality.

Preserve reconciled earnings evidence and withheld fiscal identities. Current analyst estimates
may attach an issuer period end only for an unambiguous fiscal match; source/provider dates remain
separate. Missing or conflicting accounting basis cannot support a beat/miss. Use
`fintel.get_security_earnings_event_study` when requested for event-aligned price evidence, retaining
benchmark and timing limits; it does not prove earnings caused the move.

## Recurring research

When the user has an ongoing objective covered by this skill, check `fintel.get_recurring_research_workflows` for `earnings-intelligence` if available. Use the returned cadence and caveats as reference data when proposing timing. Compare compatible dated observations using the evidence tools named in this skill. Use the recurring investment research skill for authorized setup. Report coverage gaps before concluding that nothing material changed. Offer recurring execution only when it serves the research objective and the host supports scheduling with these tools. Obtain authorization before creating a schedule or saving research state.

For guidance changes in the earnings exhibit, follow fintel-sec-filing-research when available. Use structured tools first for metrics. For disclosure claims, locate the filing or exhibit and verify the wording with fintel.get_sec_filing_section. Cite the dated SEC document and section. Flag gaps in partial coverage.
