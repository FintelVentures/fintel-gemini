# SEC filing pilot evaluations

Run these prompts with the Fintel MCP connector enabled. Verify that quotations,
dates, and document links support the answer. Treat the filing corpus and the
full-text index as separate coverage sources when assessing a zero-result query.

| Prompt | What to verify |
| --- | --- |
| Summarize Tesla's latest 10-K. | Resolve Tesla, list 10-Ks in filing-date order, and retrieve the selected annual report. Cite the report. |
| What are Apple's principal risk factors? | Open the risk-factor section of the selected annual report. Cite the dated section. |
| Which companies have mentioned tariffs in filings during the past 30 days? | Search without a CIK, apply a 30-day filing-date window, and verify each cited issuer or exhibit. State the indexed coverage. |
| Find companies that have disclosed going-concern warnings. | Use a quoted phrase and verify whether the passage refers to the filer, an auditor, or another entity. |
| Has GameStop recently disclosed any new equity offerings? | Check the relevant 8-Ks, registrations, and prospectus supplements. Distinguish amendment, registration, and consummation. |
| What does Microsoft's latest annual report say about AI infrastructure spending? | Find the report and retrieve contextual passages around the relevant language. Preserve fiscal period and units. |
| Find the latest earnings release for Nvidia. | Resolve the earnings exhibit from its parent report and cite the exhibit URL. |
| What does Amazon disclose about its debt obligations? | Retrieve the relevant text and table rows. Preserve maturity buckets, currency, and the measurement date. |
| Find semiconductor companies mentioning export restrictions. | Search across issuers, verify semiconductor association with Fintel data, and open relevant passages. |
| Compare a company's current risk factors with its previous annual report. | Retrieve the named sections from both dated filings and cite both. Identify changes from those passages. |

A credible answer distinguishes incomplete indexing or an unavailable body from an
actual absence of evidence in the reviewed filings. These are release evaluations.
