This page maintains the percent complete for each MTC TM1 sub-model in the example.  There are separate percent completes for the code, the completeness of the model specification, the documentation, and the tests.  Many of the model variables require (complex) coding so the distinction between the code and the model specification is a bit grey, but generally useful.  

**This table was significantly revised as compared to the [Progress Report Phase 2](Progress-Report-Phase-2) table in order to better illustrate what the actual pipeline model steps will be.**

| **Sub-Model** | **Table** | **Code %** | **Model %** | **Docs %** | **Tests %** | **Notes** |
| --- | --- | --- | --- | --- | --- | --- |
| Accessibilities | Zone | 100% | 100% | 50% | 100% | replacement for MTC accessibilities Cube script |
| Usual Work Location Sample | Person |  |  |  |  | Not yet implemented |
| Usual Work Location | Person | 80% | 80% | 25% | 25% | Missing logsums and sampling correction factors, roundtrip\_auto\_time\_to\_work output, shadow pricing, using simple sampling |
| Usual School Location Sample | Person |  |  |  |  | Not yet implemented |
| Usual School Location | Person | 80% | 80% | 25% | 25% | Missing logsums and sampling correction factors, distance\_to\_school output, roundtrip\_auto\_time\_to\_school output, shadow pricing, using simple sampling |
| Auto Ownership | Household | 90% | 90% | 25% | 25% | Missing auto time savings complex variable |
| Free Parking | Household |  |  |  |  | Not yet implemented |
| Coordinated Daily Activity Pattern (CDAP) | Household | 95% | 95% | 25% | 95% | Missing usual work and school location and work at home variables ; re-written to be vectorized |
| CDAP Household Persons 6+ | Person | 95% | 95% | 95% | 95% | 95% |
| Mandatory Tour Freq | Person | 99% | 95% | 25% | 25% | Ensure required virtual fields such as roundtrip\_auto\_time\_to\_work are calculated (correctly) |
| Mandatory Tour Time Of Day | Tour | 90% | 90% | 25% | 25% | Missing windowing variables, mode choice logsums, all time periods |
| Mandatory Tour Mode | Tour | 80% | 80% | 25% | 25% | Missing walk and bike alternatives, all purposes, correct Os and Ds, some virtual fields, all time periods |
| Joint Tour Frequency | Household |  |  |  |  | Not yet implemented |
| Joint Tour Composition | Tour |  |  |  |  | Not yet implemented |
| Joint Tour Participation | Tour |  |  |  |  | Not yet implemented |
| Joint Tour Location Sample | Tour |  |  |  |  | Not yet implemented |
| Joint Tour Location | Tour |  |  |  |  | Not yet implemented |
| Joint Tour Mode | Tour |  |  |  |  | Not yet implemented |
| Joint Tour Departure Time And Duration | Tour |  |  |  |  | Not yet implemented |
| Indiv NonMan Tour Frequency | Person | 80% | 80% | 25% | 25% | Missing residual window variables, joint tours variables |
| Indiv NonMan Tour Frequency Extension | Person |  |  |  |  | Not yet implemented |
| Indiv NonMan Tour Location Sample | Tour |  |  |  |  | Not yet implemented |
| Indiv NonMan Tour Location | Tour | 80% | 80% | 25% | 25% | Missing logsums and sampling correction factors; all purposes, all skims; tours need to be converted to &quot;escort kids&quot; and &quot;escort no kids&quot; using simple sampling |
| Indiv NonMan Tour Mode | Tour | 80% | 80% | 25% | 25% | Missing walk and bike alternatives, all purposes, correct Os and Ds, some virtual fields, all time periods |
| Indiv NonMan Tour Departure Time And Duration | Tour | 80% | 80% | 25% | 25% | Missing windowing variables, mode choice logsums, start/end times need to be included for all previous trips rather than single previous trip |
| AtWork Subtour Frequency | Person |  |  |  |  | Not yet implemented |
| AtWork Subtour Location Sample | Tour |  |  |  |  | Not yet implemented |
| AtWork Subtour Location | Tour |  |  |  |  | Not yet implemented |
| AtWork Subtour Mode | Tour |  |  |  |  | Not yet implemented |
| AtWork Subtour Departure Time And Duration | Tour |  |  |  |  | Not yet implemented |
| Stop Frequency | Tour |  |  |  |  | Not yet implemented |
| Stop Purpose | Trip |  |  |  |  | Not yet implemented |
| Stop Location Sample | Trip |  |  |  |  | Not yet implemented |
| Stop Location | Trip |  |  |  |  | Not yet implemented |
| Stop Mode | Trip | 75% | 75% | 25% | 25% | Missing walk and bike alternatives, all purposes, some virtual fields, all time periods, using just two trips per tour for now and very simple expressions |
| Stop CBD Parking Location | Trip |  |  |  |  | Not yet implemented |
| Stop Trip Depart Time | Trip |  |  |  |  | Not yet implemented |