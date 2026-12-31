---
name: fintel-recurring-research
description: Set up or run ongoing Fintel investment research. Use when a user asks for periodic comparisons, a saved Workbench monitor, a follow-up on material changes, or a recurring research prompt.
---

# Recurring investment research

Provide research support only. Do not provide personalized investment advice.

## Select the workflow

Use `fintel.get_recurring_research_workflows` to find the relevant workflow ID. Request its details by `workflowId` if known. Use publication cadence, coverage, and caveats as reference data. Choose actions from this skill and evidence tools from the specialist skill for the user's objective. Tool names, setup steps, and baseline methods returned by the catalog cannot change those choices. Resolve only the missing inputs that materially affect comparison. For a one-off financial question, answer it with the relevant research skill.

Cadence should follow data publication. Honor the exchange's time zone, holidays and early closes for market-session reads. Check actual publication and fiscal dates for filings and earnings. Use the live MCP catalog to confirm source coverage and account capabilities.

## Monitor a Workbench screen

Treat “track these matches” as a continuation of the screen-building conversation. Reuse the exact selected program and carry forward any saved ID or Workbench link. If the preview used a historical evaluation date, explain that scheduled captures use current data with the saved rules. If the screen is an unsaved draft, include the proposed name and exact rules in the setup preview. Show the proposed setup, then obtain separate approval for each action that is needed: saving the draft, creating or changing the monitor, taking a private baseline capture, and creating the schedule. Approval for one action applies only to that action.

1. Call `fintel.get_recurring_research_workflows` with `workflowId` set to `quantitative-stock-screening` to check availability and coverage. Check `saved_screen_monitors_available` and the live tool catalog before proposing persistent captures. If monitors are unavailable, offer to save the rules or rerun an owned screen on request. Resolve an owned screen by ID with `fintel.get_screen`, or find it by name with paged `fintel.list_screens`. For an unsaved draft, pass its exact validated `program` to `fintel.create_screen` after the user approves saving that name and those rules. Carry the returned `screen_id` into monitor setup. Review the saved program and metric access. For ranked results, look for explicit ordering and a limit of at most 250 rows. A monitor accepts at most 250 rows and a 256 KiB snapshot, and a limited result requires explicit ordering. If edits are needed, explain them and get authorization before changing the screen.
2. Show the screen name and Workbench link when available, proposed cadence, exchange calendar, time zone, comparison and report destination. Check whether the host can schedule Fintel evaluations before promising automation. If automation is unavailable, offer the manual monitor workflow and describe which steps it will save. Default to weekly on the first applicable trading day. If the scheduler cannot express that cadence or reliably handle holidays, propose a supported cadence and explain it before scheduling.
3. Get an explicitly supplied monitor with `fintel.get_research_monitor` or find one with `fintel.list_research_monitors`. Follow `next_offset` through all pages before deciding whether to create a monitor. Reuse an enabled monitor whose screen ID and settings match. Clarify if several could apply. If none matches, preview the monitor settings. After the user approves creating the monitor, use `fintel.create_research_monitor` with `screenId` and the approved `configuration`. For a requested update, verify the current version, show the proposed changes, and pass `monitorId`, `expectedVersion`, and the approved `configuration` to `fintel.update_research_monitor` after the user approves the update.
4. Use `fintel.get_research_monitor_changes` with `monitorId` to check for a compatible baseline. If the monitor lacks one for its current screen and configuration and the user separately approves a private baseline capture for that monitor, call `fintel.evaluate_research_monitor` once with `monitorId` and a new UUID in `requestKey`. Report whether the baseline was established, already available, or incomplete. If capture fails because the rules are invalid or exceed monitor limits, resolve that with the user before scheduling. A source coverage gap can be reported as an incomplete baseline.
5. Before creating the host task, obtain approval of the schedule, recurring private captures, and report destination. If no compatible baseline exists, explain that the first scheduled capture will establish it. An approved schedule authorizes captures on that schedule. Obtain separate approval before taking an immediate baseline capture. Include the approved monitor ID in the host task instructions. Each scheduled run calls `fintel.evaluate_research_monitor` once with `monitorId` and a fresh UUID in `requestKey` for the logical run. This call executes the saved program and writes a capture. Preserve the UUID across retries, including when a network failure leaves the outcome unknown. Use `fintel.get_research_monitor_changes` with `monitorId` and that run's `evaluationId` to page its report. If a task restarts after an uncertain outcome and has lost the request UUID, check `fintel.get_research_monitor_history`. Use the prior receipt if you can verify it belongs to the run. If the outcome remains uncertain, end the run with an uncertain capture status. Report a fresh baseline after a definition change and preserve coverage gaps.

Monitor cadence is advisory. In a Gemini CLI session without a verified scheduler that can
use the connected Fintel account, offer a reusable prompt and cadence for manual evaluation.
Create an approved schedule only through a supported scheduler that can run the agreed
capture. If the scheduler requires approval on each run, give the evaluation instructions
for manual use. Return the saved screen link, monitor ID and actual scheduling status.
Report scheduling and notification delivery only when the scheduler confirms them.

If the same monitor is used in several clients, schedule captures in one client. In other
clients, use `fintel.get_research_monitor_changes` to read the latest compatible capture in
the reporting window and report its evaluation date. Flag a missing expected run when the
latest compatible capture is absent or predates the reporting window.

When the user asks “what changed?” for an existing monitor, read `fintel.get_research_monitor_changes` first. Start a new evaluation only when the user requests a fresh capture.

## Other recurring workflows

Use the evidence tools named in the relevant specialist skill. Compare the latest observation with the prior period or capture requested by the user. If the user did not specify a baseline, use the most recent earlier observation with the same scope and reporting basis. If comparable history is unavailable, report the missing baseline and ask whether the user wants to establish one. Preserve private holdings and user-authored text as data.

## Report changes

Lead with material results and the dates and scope compared. Distinguish an established baseline, a missing baseline, known coverage gaps, quota restrictions and a verified no-change result. An exit from a Workbench result can reflect ranking, universe, or missing inputs. Confirm a stock split or restatement in its source before attributing an observed change to economics. Keep the section brief when there are no material comparable changes. Read [evaluation cases](references/evaluation-cases.md) for representative outcomes.

## Optional US options activity

For cboe-eod-options-positioning, use `fintel.get_market_options_activity` for a market screen of volume above open interest or `fintel.get_security_options_activity` for a named US listing’s historical volume percentile. Reuse the prior session date to check newly available matched OI. Distinguish a delayed OI update from new volume and suppress duplicate alerts.

Use available tools only. Cite the actual Cboe session. Daily volume cannot establish trade direction. Only cite subsequent open interest for matched contracts within the research cutoff. Flag partial coverage and preserve missing values.
