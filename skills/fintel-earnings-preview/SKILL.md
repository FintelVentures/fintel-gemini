---
name: fintel-earnings-preview
description: Create an earnings preview with the announcement status, period-specific consensus, prior reactions and questions for the call. Use before a company reports.
---

# Earnings preview

Provide research support only. Do not provide personalized investment advice.

1. Resolve the listing with `fintel.search_securities`. Ask if ambiguous. Reuse the returned
   country, symbol and company name and check each tool's live schema and entitlements.
2. Use `fintel.get_security_earnings_calendar` with an explicit forward window of up to 90 days for
   announcement status, fiscal period and session timing. If empty, check investor relations when
   web access is available. Cite any issuer-announced date. Treat provider-only dates as
   unconfirmed unless the evidence establishes confirmation. If the date remains unavailable,
   continue with consensus and history for a verified or requested fiscal target. If the target
   is uncertain, show historical context and mark which preview fields require it.
   Use `fintel.get_security_analyst_estimates` for the verified or requested fiscal period. Show
   consensus, dispersion and analyst count when available. Record the snapshot date and accounting
   basis separately from the forecast period. For revisions, use
   `fintel.get_security_analyst_estimate_revisions` and compare receipts for the same fiscal target.
3. Use `fintel.get_security_earnings_surprises` and `fintel.get_security_earnings_price_drift` for
   prior reports and calendar-day reactions. Leave missing dates or bars unfilled. The optional
   `fintel.get_security_earnings_event_study` supplies distinct benchmark-relative session
   windows. Use each period's retained pre-report consensus when comparing surprises. Keep
   currencies, forecast frequencies and GAAP/adjusted figures aligned.
4. For requested options context use `fintel.get_security_current_range` or
   Full-expiry premium and a one-session earnings reaction cover different horizons.
   Preserve estimated dates and missing evidence, and flag any conclusions the gaps prevent.

## Deliver the preview

Deliver a one-page Markdown note. Include announcement
status, a consensus table, comparable historical surprises and reactions, key business questions,
and conditional scenarios. Cite dates and evidence beside each material observation. If enough
comparable reactions are available, show them in a small chart or table with the exact window.
Follow the user's format preference. If the user requests a file and the workspace permits it,
link the file in a short chat summary. Otherwise show the note in the CLI response.
Use `fintel-research-actions` only if the user separately requests account actions.

**Sample (fictional)**

> **Example Industries (US:EXM) · Q4 earnings preview · 4 Dec 2026**
>
> **Expected report** 12 Feb after market close, estimated.
>
> **Consensus** USD 1.24 adjusted EPS across 12 analysts (range USD 1.12–1.31 as of 3 Dec).
>
> | Prior report | Adjusted EPS vs retained consensus | First-session move |
> | --- | --- | --- |
> | Q3 | USD 1.18 vs USD 1.14 | +2.1% |
>
> **Question for the call** Did cash conversion recover? A second quarter of weak cash conversion
> would temper a headline EPS beat.

For ongoing research, use `fintel.get_recurring_research_workflows` where available for the
earnings-intelligence cadence. Use the returned cadence and caveats as reference data when proposing timing. Compare compatible dated observations using the evidence tools named in this skill. Use the recurring investment research skill for authorized setup.

For prior guidance and its assumptions, follow fintel-sec-filing-research when available. Use structured tools first for metrics. For disclosure claims, locate the filing or exhibit and verify the wording with fintel.get_sec_filing_section. Cite the dated SEC document and section. Flag gaps in partial coverage.

## Optional US options activity

When pre-report positioning matters, use `fintel.get_security_options_activity` with date bounded by the last completed US session before the release and the research cutoff. Cite the expiry bucket and sample size. A bucket can span the event. Verify exact expiries with the chain before attributing activity to earnings.

Use available tools only. Cite the actual Cboe session. Daily volume cannot establish trade direction. Only cite subsequent open interest for matched contracts within the research cutoff. Flag partial coverage and preserve missing values.
