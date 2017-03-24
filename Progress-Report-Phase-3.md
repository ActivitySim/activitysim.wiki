This page maintains the percent complete for each sub-model we're working on.  There are separate percent completes for the code, the completeness of the model specification, the documentation, and the tests.  Many of the model variables require (complex) coding so the distinction between the code and the model specification is a bit grey, but generally useful.  

**This table is significantly revised as compared to [Progress Report Phase 2](Progress-Report-Phase-2) in order to better illustrate the sub-models to be implemented.**

| **MTC Travel Model One Sub-Model** | **Table** | **Code %** | **Model %** | **Docs %** | **Tests %** | **Notes** |
| --- | --- | --- | --- | --- | --- | --- |
| Accessibilities | Zone | 100% | 100% | 50% | 100% | replacement for MTC&#39;s accessibilities Cube script |
| Usual Work Location Sample | Person | 0 | 0 | 0 | 0 | 0 |
| Usual Work Location | Person | 80% | 80% | 25% | 25% | Missing logsums, destination sampling and sampling correction factors, roundtrip\_auto\_time\_to\_work output, shadow pricing |
| Usual School Location Sample | Person | 0 | 0 | 0 | 0 | 0 |
| Usual School Location | Person | 80% | 80% | 25% | 25% | Missing logsums, destination sampling and sampling correction factors, distance\_to\_school output, roundtrip\_auto\_time\_to\_school output, shadow pricing |
| Auto Ownership | Household | 90% | 90% | 25% | 25% | Missing auto time savings complex variable |
| Free Parking | Household | 0 | 0 | 0 | 0 | 0 |
| Coordinated Daily Activity Pattern (CDAP) | Household | 95% | 95% | 25% | 95% | Missing usual work and school location and work at home variables ; re-written to be vectorized |
| CDAP Household Persons 6+ | Person |   |   |   |   |   |
| Mandatory Tour Freq | Person | 99% | 95% | 25% | 25% | Ensure required virtual fields such as roundtrip\_auto\_time\_to\_work are calculated (correctly) |
| Mandatory Tour Time Of Day | Tour | 90% | 90% | 25% | 25% | Missing windowing variables, mode choice logsums, all time periods |
| Mandatory Tour Mode | Tour | 80% | 80% | 25% | 25% | Missing walk and bike alternatives, all purposes, correct Os and Ds, some virtual fields, all time periods |
| Joint Tour Frequency | Household | 0 | 0 | 0 | 0 | 0 |
| Joint Tour Composition | Tour | 0 | 0 | 0 | 0 | 0 |
| Joint Tour Participation | Tour | 0 | 0 | 0 | 0 | 0 |
| Joint Tour Location Sample | Tour | 0 | 0 | 0 | 0 | 0 |
| Joint Tour Location | Tour | 0 | 0 | 0 | 0 | 0 |
| Joint Tour Mode | Tour | 0 | 0 | 0 | 0 | 0 |
| Joint Tour Departure Time And Duration | Tour | 0 | 0 | 0 | 0 | 0 |
| Indiv NonMan Tour Frequency | Person | 80% | 80% | 25% | 25% | Missing residual window variables, joint tours variables, tour extension probabilities |
| Indiv NonMan Tour Frequency Extension | Person | 0 | 0 | 0 | 0 | 0 |
| Indiv NonMan Tour Location Sample | Tour | 0 | 0 | 0 | 0 | 0 |
| Indiv NonMan Tour Location | Tour | 80% | 80% | 25% | 25% | Missing logsums, destination sampling and sampling correction factors; all purposes, all skims; tours need to be converted to &quot;escort kids&quot; and &quot;escort no kids&quot; |
| Indiv NonMan Tour Mode | Tour | 0 | 0 | 0 | 0 | 0 |
| Indiv NonMan Tour Departure Time And Duration | Tour | 80% | 80% | 25% | 25% | Missing windowing variables, mode choice logsums, start/end times need to be included for all previous trips rather than single previous trip |
| AtWork Subtour Frequency | Person | 0 | 0 | 0 | 0 | 0 |
| AtWork Subtour Location Sample | Tour | 0 | 0 | 0 | 0 | 0 |
| AtWork Subtour Location | Tour | 0 | 0 | 0 | 0 | 0 |
| AtWork Subtour Mode | Tour | 0 | 0 | 0 | 0 | 0 |
| AtWork Subtour Departure Time And Duration | Tour | 0 | 0 | 0 | 0 | 0 |
| Stop Frequency | Tour | 0 | 0 | 0 | 0 | 0 |
| Stop Purpose | Trip | 0 | 0 | 0 | 0 | 0 |
| Stop Location Sample | Trip | 0 | 0 | 0 | 0 | 0 |
| Stop Location | Trip | 0 | 0 | 0 | 0 | 0 |
| Stop Mode | Trip | 75% | 75% | 25% | 25% | Missing walk and bike alternatives, all purposes, correct Os and Ds, some virtual fields, all time periods, Use actual trips instead of tours |
| Stop CBD Parking Location | Trip | 0 | 0 | 0 | 0 | 0 |
| Stop Trip Depart Time | Trip | 0 | 0 | 0 | 0 | 0 |