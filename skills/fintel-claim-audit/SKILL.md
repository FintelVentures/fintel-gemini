---
name: fintel-claim-audit
description: Check financial claims in supplied text or a discussion against cited evidence and available Fintel observations. Identify unsupported, stale, conflicting or unverifiable claims and citation mismatches without manufacturing outside support.
---

# Claim audit

Grade only the claims and evidence the user supplied, plus facts you can verify through the Fintel
tools. Do not manufacture outside support.

For each important claim report: supported, unsupported, stale, conflicting or unverifiable; the
evidence and its date; any citation mismatch or conflicting dates; and the confidence the evidence
justifies. Verify figures that Fintel can check (ownership, insider trades, short interest,
earnings) with the relevant tool and show the returned value next to the claim.

## Optional US options activity

For US options claims, use `fintel.get_market_options_activity` to check volume above reported open interest or `fintel.get_security_options_activity` for a listing’s own historical volume percentile. Match the claimed date and denominator. A truncated screen cannot disprove a claim. Mark claims about sweeps, buyers or individual trades unverifiable from daily data.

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

For the precise claim and any qualifying language, follow fintel-sec-filing-research when available. Use structured tools first for metrics. For disclosure claims, locate the filing or exhibit and verify the wording with fintel.get_sec_filing_section. Cite the dated SEC document and section. Flag gaps in partial coverage.
