---
name: fintel-peer-comparison
description: Compare a company with its curated Fintel peers using consistent growth, profitability and valuation metrics. Use for comparable-company analysis rather than a single multiple or an invented peer universe.
---

# Peer comparison

Provide research support only. Do not provide personalized investment advice.

Resolve the subject through `fintel.search_securities`, then call both
`fintel.get_security_peers` and `fintel.get_security_peer_analysis` with its returned country/symbol.
Preserve the returned peer-selection method and company names. Do not silently replace the curated
set with model-selected companies. Additional user-specified comparables must be labelled separately.
This is public read-only research and needs no private account tools.

Read metric definitions, currency, units, financial periods, rank direction, population count and
missing/excluded observations from the responses. Use the live metric catalog/definitions when a
key is unclear; do not guess aliases. Separate incompatible periods/bases and currencies. Prefer
returned ranks/medians to arithmetic on a truncated excerpt. If calculating a rank or median,
show inputs, direction, tie policy and the compared non-null population; do not convert missing
values into zero. A negative earnings multiple is not evidence of cheapness.

Return the peer universe and provenance, a compact consistent growth/profitability/valuation
comparison, rankings only where comparable, the principal trade-offs, contrary evidence and what
would change the comparison. Disclose excluded metrics/names and partial or denied coverage. If
either required peer tool fails, stop the complete comparison rather than inventing a substitute
peer set or full-population ranking. Coverage varies by security and entitlement.

For an additional cross-currency valuation input, use `fintel.get_fx_rates` when available. Set `as_of` to the input's valuation date and preserve the original currency, requested date, actual rate date and quote direction. Carry through any FX evidence already returned by Fintel's peer or valuation tools. Leave a conversion unavailable when retained FX is missing.

## Factor comparison

When the question calls for comparing factor profiles, use `fintel.get_security_factor_profile` for
the subject and one or two relevant peers from the returned set or the user's list. Keep the same
ten axes and 0–100 scale. Show charts side by side where the host supports it and use a shared
table otherwise. Mark unavailable scores and call out differing effective dates. Follow the
existing peer evidence workflow for the financial metrics and peer-selection provenance.

## Evidence and conclusions

Define the requested security/universe, horizon and benchmark; state unspecified or not
applicable rather than inventing them. Validate observation dates, units, financial periods,
coverage and conflicting sources before combining evidence. Show formulas, input lineage and
explicit assumptions for calculations. Keep observations, inferred signals and scenarios separate.
Return a conclusion with contrary evidence, unresolved questions and what would change the
assessment. Save or monitor only when requested, through the existing authorization and
confirmation controls; a research request does not authorize persistent changes.

For monetary comparisons preserve original values/currencies and dated direct or inverse FX
evidence; missing, contradictory or invalid rates cannot be replaced with current FX. FCF yield
uses verified matching LTM CFO/capex and a positive dated market cap, with FCF converted into cap
currency at the cap valuation date. Preserve `original_value`, `original_currency`, `fx_rate`,
`fx_rate_date` and `fx_valuation_date` from calculation inputs. Display FCF and cap can use their
own observation-date FX, so dividing displayed values may not reproduce the returned yield.
Do not override it with that quotient. Respect withheld stale/mixed price bases, unsupported
non-US split-adjusted growth, missing currencies and source/period coverage.

## Optional US options activity

When comparing US options positioning, use `fintel.get_security_options_activity` for the requested peers on the same retained date. Match side, expiry and moneyness buckets and disclose sample sizes. Each percentile uses the listing’s own history. Exclude unavailable comparisons from rankings.

Use available tools only. Cite the actual Cboe session. Daily volume cannot establish trade direction. Only cite subsequent open interest for matched contracts within the research cutoff. Flag partial coverage and preserve missing values.

## Recurring research

When the user has an ongoing objective covered by this skill, check `fintel.get_recurring_research_workflows` for `valuation-opportunity-monitor` if available. Use the returned cadence and caveats as reference data when proposing timing. Compare compatible dated observations using the evidence tools named in this skill. Use the recurring investment research skill for authorized setup. Report coverage gaps before concluding that nothing material changed. Offer recurring execution only when it serves the research objective and the host supports scheduling with these tools. Obtain authorization before creating a schedule or saving research state.
