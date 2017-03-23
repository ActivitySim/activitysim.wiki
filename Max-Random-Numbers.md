The number of random numbers consumed by the MTC Travel Model One sub-models is described below.

| MTC Travel Model One Sub-Model | Table | Max Random Numbers | Typical Iterations |
| --- | --- | --- | --- |
| Usual Work Location Sample | Person | 30 | 3 to 5 |
| Usual Work Location | Person | 1 | 3 to 5 |
| Usual School Location Sample | Person | 30 | 3 to 5 |
| Usual School Location | Person | 1 | 3 to 5 |
| Auto Ownership | Household | 1 |   |
| Free Parking | Household | 1 |   |
| Coordinated Daily Activity Pattern (CDAP) | Household | 1 |   |
| CDAP Household Persons 6+ | Person | HH Size - 5 |   |
| Mandatory Tour Freq | Person | 1 |   |
| Mandatory Tour Time Of Day | Tour | 1 |   |
| Mandatory Tour Mode | Tour | 1 |   |
| Joint Tour Frequency | Household | 1 |   |
| Joint Tour Composition | Tour | 1 |   |
| Joint Tour Participation | Tour | While loop, max ~30 |   |
| Joint Tour Location Sample | Tour | 30 |   |
| Joint Tour Location | Tour | 1 |   |
| Joint Tour Mode | Tour | 1 |   |
| Joint Tour Departure Time And Duration | Tour | 1 |   |
| Indiv NonMan Tour Frequency | Person | 1 |   |
| Indiv NonMan Tour Frequency Extension | Person | While loop, max ~30 |   |
| Indiv NonMan Tour Location Sample | Tour | 30 |   |
| Indiv NonMan Tour Location | Tour | 1 |   |
| Indiv NonMan Tour Mode | Tour | 1 |   |
| Indiv NonMan Tour Departure Time And Duration | Tour | 1 |   |
| AtWork Subtour Frequency | Person | 1 |   |
| AtWork Subtour Location Sample | Tour | 30 |   |
| AtWork Subtour Location | Tour | 1 |   |
| AtWork Subtour Mode | Tour | 1 |   |
| AtWork Subtour Departure Time And Duration | Tour | 1 |   |
| Stop Frequency | Tour | 1 |   |
| Stop Purpose | Trip | 1 |   |
| Stop Location Sample | Trip | 30 |   |
| Stop Location | Trip | 1 |   |
| Stop Mode | Trip | 1 |   |
| Stop CBD Parking Location | Trip | 1 |   |
| Stop Trip Depart Time | Trip | While loop, max 100 |   |
| **Total** |   | **&lt;400** | **&lt;700**  |