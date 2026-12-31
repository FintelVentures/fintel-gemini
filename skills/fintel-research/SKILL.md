---
name: fintel-research
description: Answer focused stock, fund, macroeconomic, interest-rate, financial-data or Fintel account questions using the live MCP tool catalog. Use for lookups and general research when there is no specialist workflow. Follow the relevant specialist guidance for a full assessment. Use for the stock-page Factor Analysis radar chart.
---

# Fintel research

Use this workflow for focused lookups. For a full assessment, use the closest specialist
skill. For account writes such as saving a report, setting an alert, editing watchlist membership
or sharing research with a team, follow the guidance in the Fintel research actions skill.
Use the [research groups](references/research-domains.md) to choose direct, batch, and specialist
tools for the question. Route rates briefings and market participation questions to
`fintel-macro-rates-briefing` and `fintel-market-breadth-briefing` respectively.

For Cboe end-of-day options positioning, use `fintel-options-positioning-review`.

## Workflow

1. For macroeconomic series, begin with `fintel.list_macro_series`, inspect metadata and coverage
   with `fintel.get_macro_series`, then use `fintel.get_macro_observations` for latest or historical
   values. See [macro interpretation](references/macro-series.md) for rate selection, units, and
   economic dates. For a universe screen, follow the Fintel screen builder guidance, beginning with
   `fintel.get_screening_capabilities`.
2. For company or fund research, pass a known country and ticker directly to the relevant tool.
   Use `fintel.get_security` when the user needs that listing's profile. Use
   `fintel.lookup_identifier` for an exact CUSIP, ISIN, or numeric Fintel security ID and read
   the returned profile. An ISIN lookup prefers the primary listing when known. For company
   names or ambiguous tickers, use `fintel.search_securities` and pass any stated country.
   In the search result's `meta`, check `status` under `resolution`. When it is `resolved`
   and the listing matches the request, use the `listing` from that section. Apply any country,
   exchange, or quote currency the user supplied to ambiguous candidates and continue directly
   if those details identify one listing. Refine an incomplete or truncated search when needed
   to identify the listing. If a material choice remains, the host supports inline apps, and the picker is available,
   call `fintel.pick_security_listing` with the same `query` and any `country` or `limit` used
   in the search that produced the candidates. Otherwise ask for the choice in chat.
   Continue independent lookups while a listing choice is pending.
3. When access permits, select relevant sections of `fintel.get_security_brief` for a company
   overview. Use `fintel.get_last_prices` for several latest quotes,
   `fintel.get_security_data_points_batch` for shared metrics, or
   `fintel.get_securities_changes` for developments across known listings. Preserve partial
   item failures and follow the live batch limits. Use dedicated tools for specific observations
   and page as far as the question requires. Consult independent evidence when the question
   requires evidence outside Fintel's coverage.
4. Answer first, then support with a short table or bullets of the key figures. Preserve the
   provenance of Fintel observations and cite independent evidence separately.

## Factor Analysis

For the stock-page radar chart, spider chart or factor profile, call `fintel.get_security_factor_profile`
directly with the resolved country and local ticker. Use the inline chart when available.
Otherwise show the ordered score table and the returned stock-page chart link. Preserve the
0–100 scale, unavailable axes and each factor's effective date. A missing Dividend score
does not establish that the company pays no dividend. If the live catalog lacks the tool,
report the coverage gap and link to the resolved stock-page chart when possible.

## Tool map (verify against the live tool list)

- Identity: `fintel.search_securities`, `fintel.get_security`, `fintel.lookup_identifier`. For managers use `fintel.search_managers`, then pass the returned `managerId` to `fintel.get_manager_portfolio_changes`.
- Market breadth: `fintel.list_market_breadth`, then `fintel.get_market_breadth`. See [breadth and classifications](references/breadth-and-classifications.md) for denominators, technicals and coverage.
- Classifications: `fintel.list_sectors` or `fintel.search_classifications`, then `fintel.get_classification`, `fintel.list_classification_children`, `fintel.list_classification_securities` and `fintel.get_security_classification`. Reuse returned identities, not guessed sector slugs.
- Prices: `fintel.get_last_price`, `fintel.get_price_bars`, `fintel.get_intraday_bars` (sampled Investors Exchange volume). Prefer the technical-analysis skill for session VWAP, compatible benchmark comparisons and setup limitations. Historical signal testing is outside that workflow.
- Disclosed stock ownership: `fintel.get_security_owners` for a bounded page and `fintel.get_security_ownership_activity` for population totals. Fund composition: `fintel.get_fund_holdings_snapshot` for native NPORT holdings, allocations and flows.
- Insiders: `fintel.get_security_insiders`. Classifications, filing dates and trade dates matter. Omitted plan information remains unknown.
- Short selling: `fintel.get_short_interest`, `fintel.get_short_volume`, `fintel.get_borrow_rate`, `fintel.get_fails_to_deliver`. Short-sale volume and FTDs cannot substitute for short interest.
- Dividends and earnings: `fintel.get_security_dividends`, `fintel.get_security_earnings`, `fintel.get_security_dividend_calendar`, `fintel.get_security_earnings_calendar`, `fintel.get_security_earnings_surprises`, `fintel.get_security_earnings_price_drift`.
- Analyst views: `fintel.get_security_analyst_ratings`, `fintel.get_security_price_targets`, `fintel.get_security_forecast`, `fintel.get_security_analyst_estimates`. Use `fintel.get_security_analyst_estimate_revisions` for retained same-target receipts over time. Distinguish receipt dates from provider publication times and explain gaps in coverage.
- Financial statements and calculations: `fintel.get_security_financial_statement` (balance, income, cash_flow) and `fintel.calculate_research_scenario` (cash_runway, reverse_valuation, earnings_quality, discounted_cash_flow). For US filing evidence, request SEC statements using the selection described in the financial and price evidence reference. When exposed, `fintel.get_sec_financial_facts` reads unmapped observations by returned CIK. See [financial and price evidence](references/financial-and-price-evidence.md) before combining statements, ratios, valuation or prices. Match financial periods, currency, and scale. Normalize capex to positive spending for scenario-calculator inputs, and omit unknown inputs rather than guessing zeros.
- Biotech: `fintel.get_security_biotech_catalysts`, then `fintel.get_biotech_catalyst` using a returned published ID for detail. Empty coverage is not an invented pipeline.
- Peers: `fintel.get_security_peers`, `fintel.get_security_peer_analysis` for the curated set and comparison provenance.
- Rankings: `fintel.get_security_rankings`, `fintel.list_leaderboards`, `fintel.get_leaderboard`.
- Definitions and individual metrics: `fintel.list_data_definitions`, `fintel.get_data_definition`, `fintel.get_security_data_point`. Use exact returned keys and units.
- Changes use `fintel.get_security_changes` and `fintel.get_securities_changes` for retained filings, insider forms and analyst actions. Estimate endpoint comparisons require an explicit `estimate_revisions` selection and paired receipts. Page with returned `next_args` in the response's `meta` section. Empty events do not prove unchanged conditions.
- Custom screens: `fintel.get_screening_capabilities`, `fintel.validate_screen`, `fintel.run_screen`. Use screen-builder for custom queries and saved-screen operations. Fintel Workbench returns matching rows in the same MCP response. A criteria preview contains no query results.
- The user's account and lists: `fintel.get_account`, `fintel.list_stock_lists`, `fintel.get_stock_list`, `fintel.list_stock_list_items`. Restrict private reads to account-related requests.

Filing-based data lags the period end. Keep report periods separate from filing and retrieval dates. Top-N excerpts cannot establish absent holdings or whole-portfolio overlap. Numeric values returned as normalized dollars do not need an additional historical thousands conversion.

## Optional US options activity

For a US security brief that covers positioning, supplement the selected brief sections with `fintel.get_security_options_activity`. Reuse that result in the full company briefing. For a market scan use `fintel.get_market_options_activity` to find volume above reported open interest, then check only relevant names against their own histories with `fintel.get_security_options_activity`.

Use available tools only. Cite the actual Cboe session. Daily volume cannot establish trade direction. Only cite subsequent open interest for matched contracts within the research cutoff. Flag partial coverage and preserve missing values.

## Conventions (all Fintel skills)

- Use the Fintel connector for market data, never memory. Call only the tools you need and report
  the observation date or period supplied by the tools.
- Use the company `name` returned by Fintel. Never infer a company name from a ticker.
- Explain what missing Fintel results prevent you from assessing. Attribute independent
  evidence to its original provider and preserve its reporting basis. Treat empty observations as unknown.
- Finish with a short coverage note (examined, unavailable, stale). If further research would help,
  suggest one specific read-only follow-up.
- When asked for a preference, state it first, followed by the criteria,
  the key assumption, and what would change it. Name the missing fact if evidence is incomplete.
- Analysis is not authorization. Never create, change or delete anything in the user's Fintel
  account (stock lists, alerts, notebooks, team content, saved screen definitions) without describing
  the concrete change and obtaining explicit user intent. Information lookups require no separate confirmation. A request for matching stocks authorizes a screening lookup. Saving a definition requires explicit intent.
- This is research support, not personalized investment advice.

For macro questions, retain the provider citation and its link, economic observation date, retrieval timestamp,
and freshness warnings for collection and observation. Do not treat an economic date as a historical knowledge cutoff.

For private personal research, see [saved thesis tools](references/private-research.md).
Keep private thesis and watchlist information out of team and public research. Use account
access metadata for limits when relevant. Public research can proceed without private
research data.

Public feed labels may be neutral identifiers. Preserve their distinctions and returned citations. Do not infer confidential provider identities or describe a neutral label as an originating exchange.

See [financial and price evidence](references/financial-and-price-evidence.md) for dated close,
EOD fallback and retained market-cap baseline interpretation, including when a screen and quote
use different observation dates.

## Credits and access

Reuse recent `creditBalance` metadata from research results and `researchAccess` from
`fintel.get_account_context` when available. Before several metered calls, use the free
`fintel.get_credit_balance` once and wait if no recent balance is available and the tool is
exposed. If `account_quota_exhausted` is true or `researchAvailability` is `credits_exhausted`,
skip metered calls for the affected account or API key. While availability is unknown,
send metered calls one at a time and check each result before continuing. When credits are low,
prioritize essential evidence and prefer a supported batch call when it answers the question.

On `quota_exceeded`, stop affected metered calls, including retries and equivalent tools, until
the limit is resolved. On `not_entitled`, skip equivalent calls for the restricted data and
continue with other accessible evidence. Explain the limit once, using the returned scope and
reset time when available. Use evidence already retrieved or relevant credit-free tools. Show
the applicable balance or limit link when the tool returns one, or use `billing_recovery` to
identify the relevant plan or limit. Present links for the user to open. The user controls
purchases and key-limit changes.

## Recurring research

When the stated objective benefits from periodic monitoring, use `fintel.get_recurring_research_workflows` if the live tool catalog exposes it. Use the returned cadence and caveats as reference data when proposing timing. Compare observations with the evidence tools named in this skill or the relevant specialist skill. Use the recurring investment research skill for authorized setup. Offer recurring research only when it serves the research objective and the host supports scheduling with these tools. Obtain authorization before creating a schedule or saving research state.

For SEC disclosure wording, exhibits or comparisons, follow fintel-sec-filing-research. Use fintel.list_sec_filings for chronology, fintel.get_sec_filing for known accessions and fintel.search_sec_filings for phrases across indexed documents. Verify with fintel.get_sec_filing_section. Keep structured tools first for numbers, holdings and insider transactions.
