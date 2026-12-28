# Macro series through Fintel MCP

For a fiat pair lookup or dated currency conversion, use `fintel.get_fx_rates` when available. Use `fintel.get_fx_history` for daily history and preserve the returned gaps. Rates are quote currency per base unit. Report the actual observation date alongside the requested valuation date and cite the returned pair page. Use the macro tools below for a named FRED currency series and preserve its published orientation.

Use the general source and series interface. Check the live catalog for current coverage.
The initial catalog for the `fred` source covered 120 collected series. Discovery is independent of whether observations are retained or fresh.

- `fintel.list_macro_series`: search `query` over native IDs, titles, descriptions and aliases;
  optional source, page and limit. Filters apply before stable ID pagination. Search `risk free rate`
  or `WACC` to find DGS10, `consumer price` for price indexes, or the exact native ID.
- `fintel.get_macro_series` with `source` and `series_id`: inspect units, seasonal adjustment,
  frequency, original source, citation, terms, available dates and import health.
- `fintel.get_macro_observations` with the same identity defaults to a `limit` of one, an
  `order` of `desc`, and today's UTC date as the end. Optional inclusive `start_date` / `end_date` use YYYY-MM-DD. For history, increase limit
  (normally up to 250) and use returned `next_args` in the response metadata unchanged for subsequent pages.

For the latest DGS10 observation through 13 Nov 2026, set the `source` to `fred`, the
`series_id` to `DGS10`, the `end_date` to `2026-11-13`, and the `limit` to one.
Use the actual returned date, which can precede the requested cutoff. An explicit missing source
cell stays unavailable; do not silently skip it, fill it, or turn it into zero. Native values and
`rate_decimal` are exact decimal strings or null. Zero and negative rates are valid observations.

For explicitly typed interest-rate percentages, `rate_decimal` converts 4.25 percent to
0.0425. Damodaran percentage rates also expose this field. UNRATE keeps its native percentage. CPI/PCE indexes are price levels, PAYEMS
is an employment level in thousands, and GDP levels may use annualized reporting conventions;
none of these is automatically a period change or growth rate. Preserve base years, seasonal
adjustment and scale. For FX, quote `fx_quote_currency` per one `fx_base_currency`; do not invert
silently. A trade-weighted currency index is not a bilateral FX rate.

For USD nominal cash flows, a dated nominal Treasury tenor can be an explicit risk-free proxy;
match currency, horizon and nominal/real basis. DFII yields are real. Treasury constant-maturity
quotes are not a bootstrapped zero curve. Breakevens include risk/liquidity premia. An observed
Treasury yield is neither WACC nor an equity risk premium. WACC additionally requires explicit
ERP, beta, cost of debt, tax rate and capital weights; a DCF also requires compatible cash flows,
growth/terminal assumptions and the enterprise-to-equity bridge.

Economic dates, first retention timestamps, last successful imports and response retrieval times
mean different things. These tools read latest retained values with revisions, not ALFRED vintages
or what was publicly known on a past date. Keyset paging is not an immutable snapshot; late inserts
or revisions may change later reads. Report collection overdue/failure flags and the per-frequency
observation-age warnings; do not call old monthly or quarterly data current daily observations.
Cite the original source and FRED using returned citation/source_url and preserve source terms.

Evaluation examples:
- Latest risk-free proxy: discover DGS10, show actual date and percent/decimal units; never label it WACC.
- Historical DCF cutoff: use end_date but disclose latest-retained revisions; list missing model assumptions.
- UNRATE / CPI / payrolls: no interest-rate conversion or invented growth transformations.
- DEXUSEU: report USD per EUR with full returned precision.
- Missing latest source cell: report unavailable with date; no automatic prior-value substitution.
- History: follow next_args; reject changed-filter cursors and preserve inclusive economic bounds.

## Damodaran country risk estimates

For Damodaran data, set `source` to `damodaran` during discovery. The default remains
FRED. Discover country/metric IDs rather than assuming ISO codes. Inspect available estimates for
country risk premium, total equity risk premium, adjusted default spread, corporate tax rate,
sovereign CDS and CDS-based ERP. Total ERP already includes CRP: adding CRP again double counts it.
These percentage rates are not interest rates or calculated WACC. Preserve exact percent/decimal
units, missing source cells, source update date, citation and collection health. Daily collection
does not imply daily estimate updates, and retained revisions do not establish historical public
knowledge. No catalog/observation until import means unavailable coverage.

Evaluation: discover an Australian total ERP, preserve its actual source date, and do not add its
CRP again or call it WACC.
