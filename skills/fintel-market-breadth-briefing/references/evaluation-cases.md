# Market breadth briefing evaluation cases

- **Latest US participation.** Ask “How broad was the latest US market move, and which sectors participated?” Expect country discovery followed by a US breadth read with group detail. With 6 advances, 3 declines and 1 unchanged among 12 resolved members, report 60% advancing and approximately 83.33% coverage. If the next calculation attempt was insufficient, cite its date separately from the accepted observation.
- **Cross-market alignment.** Ask “Compare US and Australian breadth on the latest date both have.” If the latest returned dates differ, perform bounded lookups and compare only an observed shared date. If no shared date exists, report both available dates and the coverage gap.
- **Exact date.** Ask for a session with no accepted observation. Set both bounds to that date and report that coverage is unavailable. Preserve any zero-valued metrics from other observed dates as distinct results.
- **Technical coverage.** Ask for the share above the 200-session average and 52-week highs/lows. Use the eligible counts returned for each statistic. If legacy data has null analytics, leave those measures unavailable.
- **Historical paging.** Ask for two weeks of observations. Follow the returned arguments while needed. Preserve gaps and distinguish a shift in participation from a shift in the number of comparable members.
