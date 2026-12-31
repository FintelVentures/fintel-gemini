---
name: investment-research-onboarding
description: Help users get started with Fintel, demonstrate what it can do with a live research example, or explore investment ideas when the user has yet to choose an approach. Route defined tasks and existing research directly to the relevant Fintel skill.
---

# Investment research onboarding

Use this skill when users ask what Fintel can do, how to get started, or how to explore an
open-ended research idea. Use their stated market, horizon, and interests. Ask one focused
question if a missing choice materially changes the result and a useful first pass is
impractical. For a broad request, choose one bounded example and state the market and
assumptions. When the user asks for local results and the market is unclear, ask which
listing market to use. Send defined tasks and established research directly to the
relevant workflow. If a user mentions a company as an example while asking how to get
started, use it to demonstrate the research.

## Deliver a first result

Use the connected Fintel MCP catalog and choose the relevant packaged skill.

| Research intent | Workflow |
| --- | --- |
| Check a quote, event date, or metric | Use Fintel research for a focused lookup. Reuse known listing identifiers and batch comparable lookups when supported. |
| Explore a ranking signal | Use stock discovery for a bounded shortlist. For general dividend ideas, use the Dividend Score board (`dividend-score`) when it covers the requested market and explain that it is a composite ranking. For the highest yields, use a yield ranking. |
| Find stocks that meet multiple criteria | Use screen builder to discover metric definitions, validate the rules, and run a bounded screen. |
| Understand a company or compare peers | Use company briefing or peer comparison with comparable financial periods and currencies. |
| Investigate a short, ownership, or options signal | Use the relevant specialist assessment. Start with stock discovery when the user has an open universe, then investigate a selected candidate. |
| Understand a market or rates | Use market breadth briefing or macro and rates briefing and explain how the observations relate to the question. |
| Resume existing research | Use the named watchlist, screen, or thesis and its existing workflow. Read private account data only when relevant. |

Return a dated result with citations when available, its scope, material data gaps, and
one reason to investigate further. Use plain language for a first-time researcher and
preserve the requested methodology for an experienced user. Treat results as research
candidates and distinguish observations from assumptions. Label preview results and explain
how much of the ranking is visible. Use Market Radar or Workbench
when the returned interactive view helps the user explore the results. Continue with the
structured results when Gemini CLI cannot display the view. If the connector needs
authorization, direct the user to `/mcp auth fintel` and keep the research question for the
next turn.

## Handle access and follow-up

Reuse resolved identities and evidence. For a multi-call workflow, use the credit and
access guidance in Fintel research. If access is limited, explain the scope and reset when
available, keep useful evidence already returned, and continue with permitted data that
addresses the question. Offer one concrete follow-up tied to a finding.

If the user wants to keep the work, describe what a watchlist, saved screen, or thesis
would contain and obtain approval before a persistent action. For periodic research,
use `fintel.get_recurring_research_workflows` when available and follow the recurring research
skill. Obtain approval for each action. If the Gemini CLI session lacks a verified
scheduler with access to Fintel, give the user a reusable prompt and cadence. Report a new
schedule only after the scheduler confirms it.

Use the [evaluation cases](references/evaluation-cases.md) to check routing, access, and
persistence in Gemini CLI.

## Optional US options activity

When the user wants to explore US options, use `fintel.get_market_options_activity` for a market screen of volume above open interest or `fintel.get_security_options_activity` for a specific listing’s historical volume percentile. Use the options positioning workflow for deeper analysis. Skip these calls for unrelated onboarding.

Use available tools only. Cite the actual Cboe session. Daily volume cannot establish trade direction.
