# Macro and rates briefing evaluation cases

- **Treasury curve.** Ask “Compare the US 2-year and 10-year Treasury yields on the latest shared date.” Discover both IDs, check nominal basis, and find the actual common economic date. For fixture yields of 4.20% and 4.50%, report a 10-year minus 2-year spread of 30 basis points. Missing dates or incompatible series prevent a spread calculation.
- **Mixed-frequency briefing.** Ask for CPI, unemployment and Treasury yields. Preserve each series' frequency, date and units. Report a CPI index level as a level. Calculate a year-over-year rate only from compatible periods or report the supplied rate from a matching series.
- **FX direction.** Ask for the latest EUR/USD reading. Use returned base and quote metadata and report USD per EUR. If explicitly asked for the inverse, show the reciprocal and inverted units.
- **Country ERP.** Ask for Australia's latest Damodaran total equity risk premium. Discover the series with `source` set to `damodaran`, show the provider update date and preserve the reported percent. Adding the separate country risk premium again would double count it.
- **Historical cutoff and missing value.** Ask for an observation through a historical date. If the newest returned row has an explicit missing cell, show that gap. Explain that retained revisions limit claims about data available on the cutoff date.
