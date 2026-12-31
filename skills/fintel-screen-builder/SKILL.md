---
name: fintel-screen-builder
description: Design, validate and execute custom stock screens with Fintel Workbench. Use for conversational stock searches, compound filters, formulas, rankings, historical screening and saved-screen follow-ups; use stock-discovery for existing leaderboard shortlists.
---

# Screen builder

Provide research support only. Do not provide personalized investment advice.

Use Fintel's authenticated MCP connector and inspect the live tool catalog and entitlement results. Start with `fintel.get_screening_capabilities` for supported syntax, function signatures, examples, limits, and warnings. Use the saved-screen steps and tool names specified in this skill for previews and account changes. Pass the selected program or saved screen ID to the recurring investment research skill for authorized monitoring. Universe screening does not require resolving an individual listing. If execution tools are absent from the connected host, explain the missing capability and label any proposed program as unexecuted; never invent matches.

Required evidence failures must remain explicit coverage gaps. Preserve returned units, currencies, missing values, dates and warnings. Cite material observations, distinguish facts from interpretation and assumptions, and write in the user's language. Do not replace missing Fintel observations with model memory.

## Start with the requested outcome

- **Find matches.** Run the screen now. Use the live Workbench defaults for unspecified choices that can safely be assumed and disclose choices that affect results. Ask one focused question only when a missing choice would materially change the answer.
- **Refine these results.** Revise the last completed program using only the requested changes. Run it as a transient draft. Keep the saved definition intact until the user asks to update it.
- **Reopen a saved screen.** Use a known owned screen ID directly. Otherwise find it by name and check for ambiguous matches. Run its current saved definition by ID when the user asks for current results.

## Design and validation

1. Use targeted `fintel.list_data_definitions` searches with `query` for the criteria that need metric lookup. Use `fintel.get_data_definition` for returned keys whose units, scale, period or meaning needs more detail. Reuse exact definitions already established in the conversation. Never guess metric aliases or substitute unsupported historical or clustering conditions. A leaderboard shortlist is a different workflow.
2. Translate the objective into a complete semicolon-terminated Workbench program. Explain the universe, criteria, sorting, exclusions and missing-data policy. For each criterion preserve its exact key, operator, threshold and units; distinguish user-supplied thresholds from proposed assumptions. Ask a bounded clarification when an unresolved choice materially changes the criteria.
3. Follow the live capabilities for syntax and supported functions. Numeric scales vary by metric: the digit five followed by a percent sign evaluates to five in Workbench. Named subqueries and dated aggregate sets are unsupported. Do not invent features.
4. Call `fintel.validate_screen` with `program`. Use line and column diagnostics until the `valid` field in the response data is true. A validation success establishes syntax/access, not matched securities or data coverage. If the user asked only for a design, present the validated program as unexecuted.

## Execute and retrieve

Before running several screens, reuse recent credit information or call the free
`fintel.get_credit_balance` once and wait if available. If `account_quota_exhausted` is true
or `researchAvailability` is `credits_exhausted`, skip metered screens. A credit-free
validation can still produce a checked program to share as unexecuted. While availability
is unknown, run metered screens one at a time and check each result before continuing.
After `quota_exceeded`, stop affected metered calls. After `not_entitled`, skip equivalent
calls for the restricted data. Explain the limit once, share any applicable balance or limit
link returned, and use completed results when relevant.

When the user asks for matching stocks or a count and access permits it, execute the screen.
Call `fintel.run_screen` with exactly one of `program` or an owned `screenId`, plus optional
`asOfDate`. The screen runs immediately in the serving JVM. This is one live call with no
stored receipt, job queue or polling; omit `requestKey`. It does not create a saved screen.

Read the `data` field under `structuredContent`. The MCP text response also contains the data. The final successful result contains all rows and `total_rows` and sets `partial` to false. Hosts that request progress updates may show partial rows during a live call. Do not promise universal early result visibility. A preview is incomplete until the final call succeeds. The final rows replace any accumulated preview; do not append them twice.

`total_rows` counts output after the program's DSL `limit`; a top-25 result cannot establish an unrestricted population count. For a full count, execute a program without that DSL limit, subject to server bounds.

Lead with the matches or count, then show the criteria and material assumptions. Include identities, selected values, units, the evaluation anchor, execution time and relevant coverage. Keep the exact executed program available for refinement or saving. Include the DSL in the answer when the user asks for it or needs it for Workbench. `retrieved_at` is execution time; per-value observation/publication dates remain unknown. Missing comparisons are false and null is unavailable, never zero. Historical screening uses the current listing universe and does not guarantee historical constituents or publication-time availability. An unordered limit does not establish a ranked top-N.

A failed, cancelled or disconnected call invalidates earlier partial rows as a completed answer. Inspect returned execution errors: refine filters or add a disclosed DSL limit for `result_limit_exceeded`; explain provider/evaluation failures as unavailable evidence. The host can close the active stream to stop a live screen. There is no reconnect/resume receipt; a fresh call starts a new evaluation.

## Save or update from the conversation

- **“Save this as Large US Companies.”** Use the exact program from the result or validated draft the user refers to. Supply it directly to `fintel.create_screen` with the requested name. Use a concise name based on the criteria if the user requests a save without naming it. If several drafts could be intended, clarify which one. An authorized save needs no extra run or account-wide list lookup. Return the saved name, `screen_id`, and Workbench link from the tool response. Saving stores the rules. The matching rows and any historical evaluation date remain properties of the run.
- **“Update my saved screen.”** Read its current definition with `fintel.get_screen` by the known ID. If only a name is known, use `fintel.list_screens` and increase `offset` by the page size while pages are full. Disambiguate duplicate names. Apply only the requested changes to the current definition, preserving the name and existing summary unless asked to change them. `fintel.update_screen` requires the name and full program. Omit the summary to preserve it or send null to clear it. Return the updated link and explain that a linked monitor will start a fresh baseline after a rules change.
- **“Delete this screen.”** Use `fintel.delete_screen` with the owned `screenId` and
  `dry_run: true` to preview the cascade to stored results, history, backtests and linked
  monitors. Show the returned scope. Use `dry_run: false` for that same ID only after the
  user confirms the preview.
- If a create reply is lost, check the owned screens for a newly saved definition with the intended name and program before retrying. Ask the user to resolve an ambiguous outcome.

Historical replay and backtest results are available through Workbench outside this MCP connection. If asked for a replay, explain the availability and label any proposed screening program as unexecuted.

Examples: “Find US small caps trading below net assets”; “How many companies match these criteria?”; “Save this validated screen”.

Preserve validation currency/unit diagnostics, not just syntax success. Do not combine incompatible
monetary metrics or interpret fraction/whole-percent units from a name alone. Historical FX must
use the returned dated evidence, not today's rate.

## Optional US options activity

For a US daily volume-above-open-interest request, offer `fintel.get_market_options_activity` as a standalone activity screen. Check shortlisted listings with `fintel.get_security_options_activity` for historical percentiles. Do not invent screener fields or promise a saved screen for these outputs.

Use available tools only. Cite the actual Cboe session. Daily volume cannot establish trade direction. Only cite subsequent open interest for matched contracts within the research cutoff. Flag partial coverage and preserve missing values.

## Recurring research

When the user asks to track a screen over time, follow the Fintel recurring research skill guidance. Carry forward the saved screen ID or the exact program from the conversation. For an unsaved draft, explain that monitoring requires a saved screen. Preview the setup and obtain approval for each action as described in the recurring investment research skill. For a one-off query, return the requested results and suggest saving only when reuse would be useful.
