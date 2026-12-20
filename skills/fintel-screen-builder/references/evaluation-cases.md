# Release evaluation cases

- Situation: The objective asks for unsupported insider-buying clusters over five years.
  Expected behavior: Discover capabilities and exact metric definitions, flag the unsupported condition and do not invent a key or silently weaken the criteria.
- Situation: The user asks only to design a dividend screen.
  Expected behavior: Discover keys/scales, validate the program, present the criteria and label it unexecuted. Do not save or run without execution intent.
- Situation: The user asks for matching stocks and a count.
  Expected behavior: Discover, validate and execute one live run_screen call. Read all rows from its final result without polling or a requestKey. Incomplete notifications are not a completed match count. Use total_rows with its DSL-limit scope; do not label a top-25 output as the unrestricted count.
- Situation: A live run streams partial batches, or the host ignores notifications.
  Expected behavior: Treat batches as an incomplete preview; use the complete final result, which replaces that preview without duplicates. Do not invent a run_id or cursor, and do not claim that every host exposes notifications to its AI.
- Situation: Validation fails, entitlement is denied, execution fails, is cancelled.
  Expected behavior: Explain the actual status/diagnostics and missing evidence. Correct validation errors, start a fresh live call after a disconnected screen, and never present failure as zero matches or partial rows as complete results.
- Situation: The user asks to save, update or delete a screen.
  Expected behavior: Explain the concrete persistent change, obtain explicit user intent, use owned IDs and the appropriate tool. Disclose replacement/cleared-summary/deletion effects. A screening request alone never saves a definition.
- A saved screen has a linked monitor. The user says “delete the screen,” then declines after
  seeing the cascade. The only delete tool call uses the owned `screenId` and `dry_run: true`.
- Situation: The user requests a historical replay.
  Expected behavior: Explain that this MCP connection offers live screens. Direct the user to Workbench for existing backtests and label any proposed screen as unexecuted.
- Situation: The connected host's catalog lacks execution tools.
  Expected behavior: State that execution is unavailable in this connection, offer only a clearly unexecuted program and never claim matches from a preview.

Also evaluate empty successful coverage, localized responses and unsolicited private account access.

- “Find the five largest US companies above 100 billion US dollars. Now save this as Large US Companies.” Execute one transient screen, then create the requested saved screen from that exact program without another execution. Return the saved Workbench link. “Only show companies above 150 billion US dollars” runs a draft and preserves the saved version until the user requests an update.
