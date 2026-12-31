---
name: fintel-investment-thesis
description: Build a sourced investment thesis for one company with supporting and contradicting evidence, catalysts, risks, assumptions and invalidation conditions. Use for a deep dive or investment case rather than a narrow metric or specialist assessment.
---

# Investment thesis

## Output

1. **Thesis** in one or two sentences.
2. **Supporting evidence** and **contradicting evidence**, each with date and source tool.
3. **Catalysts** and **risks**, ranked by likely relevance.
4. **Key assumptions** and open **valuation questions**.
5. **Invalidation conditions**: specific, observable events that would make the thesis wrong.

## Evidence plan (bounded)

Resolve the security, then gather only what the thesis needs from: ownership
(`fintel.get_security_owners`), insiders (`fintel.get_security_insiders`), short interest
(`fintel.get_short_interest`), earnings and dividends (`fintel.get_security_earnings`,
`fintel.get_security_dividends`), analyst views (`fintel.get_security_analyst_ratings`,
`fintel.get_security_price_targets`) and rankings (`fintel.get_security_rankings`). Keep the call
count small; omit optional sources that are irrelevant and say so.

For a factor-related question, use `fintel.get_security_factor_profile` when available to identify
specific strengths or weaknesses to investigate. Check material drivers using dated financial,
ownership or sentiment evidence. Preserve missing axes and quote the applicable effective date.

## Optional US options activity

If a US thesis depends on unusual options volume, check `fintel.get_security_options_activity` against the stated time horizon. Report comparable observations and concentration, and specify which later OI evidence would change the interpretation. Avoid making activity alone a thesis trigger.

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

When the user requests continuity with their private saved research, discover
`fintel.get_research_context` after resolving the listing, then retrieve only relevant owned thesis
versions. Separate saved beliefs from current evidence. `fintel.check_thesis_evidence` compares
supported retained sources without refreshing or monitoring them; unchanged does not mean fresh.
For requested saves/revisions, preview the exact complete snapshot and reason and obtain approval
before `fintel.create_research_thesis` / `fintel.revise_research_thesis`. Follow the live version,
approved and idempotency controls. Never read or publish private theses into a team/public context.

## Recurring research

When the user has an ongoing objective covered by this skill, check `fintel.get_recurring_research_workflows` for `investment-thesis-monitor` if available. Use the returned cadence and caveats as reference data when proposing timing. Compare compatible dated observations using the evidence tools named in this skill. Use the recurring investment research skill for authorized setup. Report coverage gaps before concluding that nothing material changed. Offer recurring execution only when it serves the research objective and the host supports scheduling with these tools. Obtain authorization before creating a schedule or saving research state.

For disclosures supporting or contradicting each thesis premise, follow fintel-sec-filing-research when available. Use structured tools first for metrics. For disclosure claims, locate the filing or exhibit and verify the wording with fintel.get_sec_filing_section. Cite the dated SEC document and section. Flag gaps in partial coverage.
