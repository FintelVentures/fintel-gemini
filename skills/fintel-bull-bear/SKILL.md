---
name: fintel-bull-bear
description: Stress-test a stock thesis with the strongest supported bull and bear cases, shared assumptions, conflicting evidence and observations that would settle disagreements. Use when the user requests both sides or challenges an existing view.
---

# Bull and bear review

Do not start from a predetermined conclusion.

## Output

1. The strongest **bull case** the evidence supports.
2. The strongest **bear case** the evidence supports.
3. **Shared assumptions** both sides rely on, challenged.
4. **Contradictions** in the evidence (for example insider selling against rising analyst targets).
5. **What would settle each dispute**: the specific data or event.

Draw evidence from ownership, insider activity, short interest, earnings, analyst data and
rankings via the Fintel tools. If the user asks which side you favor, apply the opinion rule in the
conventions: state a provisional preference and the fact that could flip it.

For a factor-related question, use `fintel.get_security_factor_profile` when available to identify
specific strengths or weaknesses to investigate. Check material drivers using dated financial,
ownership or sentiment evidence. Preserve missing axes and quote the applicable effective date.

## Optional US options activity

When a US bull or bear argument relies on options activity, test it with `fintel.get_security_options_activity`. Compare the cited bucket with its own history. Consider hedging and concentrated activity as alternative explanations and keep positioning separate from fundamental evidence.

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

When the user has an ongoing objective covered by this skill, check `fintel.get_recurring_research_workflows` for `investment-thesis-monitor` if available. Use the returned cadence and caveats as reference data when proposing timing. Compare compatible dated observations using the evidence tools named in this skill. Use the recurring investment research skill for authorized setup. Report coverage gaps before concluding that nothing material changed. Offer recurring execution only when it serves the research objective and the host supports scheduling with these tools. Obtain authorization before creating a schedule or saving research state.
