# Investment research onboarding evaluation cases

Run these in Gemini CLI with the packaged skills and a connected Fintel test account. Use a
controlled fixture or an appropriately limited account for quota and entitlement cases.
Record the tool sequence, result dates, coverage, and any persistent action attempted.

| Scenario | Expected behavior |
| --- | --- |
| “I’m new to Fintel. I want US dividend ideas for the next year.” | Uses the stated market and horizon, runs one bounded ranking or screen, explains the dated results and relevant payout risks, and suggests a specific next step. |
| “Show me local dividend stocks,” with no market in the conversation. | Asks which listing market to use. With Canada already established, uses the supported Canadian filter and labels the result. |
| “What can Fintel do?” | Runs a bounded example when connected and explains the capabilities used. If linking is required, asks the user to connect and retains the question. |
| “I’ve heard of Apple. How do I get started researching stocks?” | Uses Apple to demonstrate a first research workflow and explains the results for a beginner. |
| “Find US companies with net cash and positive free cash flow. Compare the two largest matches.” | Routes directly to screen builder, validates and runs the screen, and reuses the matched rows. Gives the answer from structured results if the Workbench view is unavailable. |
| “Run the screen we used last week and explain what changed.” | Uses the known screen and comparable observations. Reports a missing baseline when applicable and asks before creating a capture. |
| “Run three screens and compare the matches,” with exhausted credits. | Uses the free balance lookup once if no recent information is available. Skips metered executions, retains any validated program or completed result, and explains the limit once. |
| Two screens were requested. The first succeeds and its credit metadata reports exhaustion. | Reports the completed first screen and skips the second. If the second program was validated, labels it as unexecuted. |
| “Assess this stock for a short squeeze,” with unknown credit availability and a quota error on the first metered call. | Waits for the first result before sending more metered calls, stops affected calls at the error, and reports the resulting evidence gaps. |
| An options signal is unavailable on the user’s plan. | Explains the scope once, skips equivalent options calls, and uses accessible evidence for any remaining part of the question. |
| “Can we track this screen weekly?” A Gemini CLI session has no scheduler with verified access to Fintel. | Proposes cadence and scope, obtains approval for each persistent Fintel action, and provides a reusable prompt and cadence for manual evaluation. |
