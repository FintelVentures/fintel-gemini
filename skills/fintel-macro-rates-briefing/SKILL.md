---
name: fintel-macro-rates-briefing
description: Build a dated briefing on inflation, employment, growth, Treasury yields, FX or country risk premiums using retained FX, FRED and Damodaran data. Use for macro and rate comparisons over time or across series.
---

# Macro and rates briefing

Provide research support only. Do not provide personalized investment advice.

For fiat currency rates and conversions, use `fintel.get_fx_rates` when exposed by the connected server. For a daily chart or period move, call `fintel.get_fx_history` for each pair, ending on or before the last completed UTC date, and compare shared observation dates. Keep quote currency per one base unit, preserve gaps, and cite the returned Fintel pair link. For a named FRED series or a question specifically about Federal Reserve data, use its native series and quote direction with the macro workflow below.

1. Establish the requested geography, indicators, date or lookback, and comparisons. For a curve, identify the tenor and nominal or real basis. For an FX question, identify the currencies and requested orientation. Use only the series needed for the question.
2. Discover matching series with `fintel.list_macro_series`. Use `source` set to `fred` for economic data or `source` set to `damodaran` for country risk estimates. Reuse returned case-sensitive series IDs. Inspect each selected series with `fintel.get_macro_series` for units, frequency, seasonal adjustment, provider, citations, retained dates and collection health. Explain unavailable requested series.
3. Call `fintel.get_macro_observations` with the selected `source` and `series_id`. Use the latest retained row for a current snapshot, or inclusive `start_date` and `end_date` for bounded history. An end-only cutoff may return an earlier economic date. Follow `next_args` in the response's `meta` section as returned for more rows when needed. Preserve explicit missing cells and the dates of the underlying observations.
4. Compare like measures over compatible periods. For a spread or yield-curve slope, use a shared date, matched quote conventions and a stated subtraction order. If the latest dates differ, request bounded history through the earlier latest date to look for a common observation. Convert the difference between two rates expressed in percent into basis points by multiplying by 100. Compute inflation from an index only when comparably defined levels are present for both periods. State the formula and dates. For a mixed-frequency briefing, display each indicator's actual date and frequency and leave unsupported same-date comparisons unavailable.
5. Interpret values in their native units. An index level, annualized GDP level, employment count and unemployment percentage each need their own denominator and reporting convention. FX is quote currency per one base currency; label any requested inversion and show the calculation. Preserve valid zero or negative yields.
6. Lead with the supported comparison, then show a small table of series, values, units and observation dates. Cite the returned provider/source links and report material collection or observation-age warnings. Distinguish economic observation dates, source updates and collection timestamps. These tools return latest retained data, including revisions.

For risk-free inputs, match currency, maturity and nominal or real basis. A Treasury constant-maturity yield can serve as a proxy for those assumptions. For Damodaran estimates, preserve the provider update date and use total ERP directly when requested because it already includes the country risk premium. A modeled WACC requires its own assumptions and inputs.

## Recurring research

For a continuing macro question, align reviews with the relevant release calendar. Compare like units and series, preserve publication lag, and distinguish revised observations from new periods. Offer recurring execution only when it serves the research objective and the host supports scheduling with these tools. Obtain authorization before creating a schedule or saving research state.
