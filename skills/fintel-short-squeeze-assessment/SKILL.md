---
name: fintel-short-squeeze-assessment
description: Create a short-squeeze scorecard for one stock using short interest, borrowing conditions and price and volume evidence. Use for security-level squeeze research.
---

# Short-squeeze assessment

Provide research support only. Do not provide personalized investment advice.

Before requesting the evidence set, reuse recent credit information or call the free
`fintel.get_credit_balance` once and wait if available. If `account_quota_exhausted` is true
or `researchAvailability` is `credits_exhausted`, skip affected metered calls. Listing
search is credit-free and can help interpret existing evidence. While availability is
unknown, fetch metered evidence one call at a time and check each result before continuing.
On `quota_exceeded`, stop affected metered calls. On `not_entitled`,
skip equivalent calls for the restricted data. Explain the limit once, share any applicable
balance or limit link returned, and use evidence already retrieved.

1. Resolve the listing with `fintel.search_securities`. Ask if ambiguous and reuse the returned
   country, symbol and company name. Check live schemas and entitlement results.
2. When access permits, fetch bounded observations from `fintel.get_short_interest`, `fintel.get_borrow_rate` and
   `fintel.get_price_bars`. Compare reported short shares and days to cover, borrow fee and
   provider-specific inventory, and dated price and volume. Short float requires a sourced,
   compatible float denominator. Keep settlement dates, lending timestamps and market sessions
   distinct. Sampled intraday Investors Exchange volume and consolidated daily volume have different coverage.
3. Use `fintel.get_short_volume` or `fintel.get_fails_to_deliver` only for relevant, accessible context.
   Short-sale volume measures shares traded and marked short. FTDs do not establish illegal
   activity or a forced-buy date. If using `fintel.get_last_price`, distinguish a dated EOD fallback from a
   retained trade. Keep stale prices and newer daily bars on their own dates.
4. Assess crowding, borrow pressure and price confirmation separately. Give counterevidence and
   the next observation that could change the view. High short interest alone gives no squeeze
   timing or probability. Label denied, stale or incomplete reads and keep missing inputs blank.

## Deliver the scorecard

Deliver a dated Markdown scorecard with citation links. For each signal
show its observation date, value, interpretation and coverage. Add a dated chart of price and volume if
enough comparable daily bars are available and the host supports charting. Respect the user's
format preference. If the user requests a file and the workspace permits it, link the file with
a brief summary. Otherwise show the scorecard in the CLI response. Follow the Fintel
research actions guidance only if the user separately requests account actions.

## Fictional scorecard example

Example Industries, US listing EXM, 4 Dec 2026. Crowding is elevated. Borrow and trading evidence give mixed support.

- **Crowding.** On the 30 Nov settlement date, 12.4 million short shares and 5.1 days to cover indicated elevated crowding versus the prior settlement.
- **Borrow.** On 3 Dec, the fee at the same provider fell from 9 percent to 6 percent, indicating easing pressure.
- **Trading.** On 3 Dec, the price rose 4 percent on 80 percent of its prior 20-session average volume, giving limited volume confirmation.

Recheck if borrow costs rise and the stock breaks its recent high on stronger volume.

For ongoing research, use `fintel.get_recurring_research_workflows` where available for the
short-squeeze radar or securities lending cadence. Use the returned cadence and caveats as reference data when proposing timing. Compare compatible dated observations using the evidence tools named in this skill. Use the recurring investment research skill for authorized setup.

For registered shares versus actual issuance, follow fintel-sec-filing-research when available. Use structured tools first for metrics. For disclosure claims, locate the filing or exhibit and verify the wording with fintel.get_sec_filing_section. Cite the dated SEC document and section. Flag gaps in partial coverage.

## Optional US options activity

For US options context, use `fintel.get_security_options_activity` to check near-dated out-of-the-money call volume against history. Check whether activity is concentrated in one series. Keep this separate from reported short interest and borrow data. High call volume cannot establish dealer hedging, covering or a squeeze.

Use available tools only. Cite the actual Cboe session. Daily volume cannot establish trade direction. Only cite subsequent open interest for matched contracts within the research cutoff. Flag partial coverage and preserve missing values.
