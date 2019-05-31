This page maintains possible future features for the activitysim platform.  Additional possible future features are in the [Issues](https://github.com/ActivitySim/activitysim/issues).

| **Feature**   | **Description** | **Benefits**| **Costs/Issues**  | **Desired Date/Phase** | 
|---------------|-----------------|-------------|-------------------|------------------|
| Estimation mode | read HH, person, tour, trip survey files in activitysim output formats and append submodel choices and attributes and write out results in order to use the files for estimation of submodel coefficients | avoid duplicating complex data processing code; already in DaySim | significant implementation cost | 2020? |
| Transit virtual path building | [transit virtual path building](Multiple-Zone-Systems-Design#transit-virtual-path-building) | better representation of transit LOS; already in ODOT, SANDAG and TM2 models | potential performance issuses | 2020? |
| 30 minute time periods | 30 minute instead of 1 hour time periods | Better temporal sensitivity | More choices, but not more logsums since logsums use the more aggregate skim time periods | ? |
| ARC stop time choice model | Stop departure time choice model instead of simple lookup table | Sensitive to policy variables | ? | ? |
| Telecommuting (work-from-home) | | | | | 
| Transit pass and toll transponder ownership | | | | |
| Explicit school pickup/dropoff model ||||
| (Capacity constrained) CBD parking location choice model | MTC TM1 has two parking models: free parking eligibility at the person level and CBD parking location choice at the stop/trip level. The free parking eligibility model uses household and person level information (including work location choice) to identify if the person has free parking at work. The CBD parking location model is segmented by mandatory free, mandatory paid, and non-mandatory and is only run if the stop destination choice is the user specified CBD (as coded as a TAZ attribute). The model requires a distance skim and parking cost by TAZ. Unlike other parking location models, the TM1 CBD parking location model is not shadow priced (i.e. iterated based on capacity). The new procedures will be described in the online documentation. |||
| OD demand matrix building at the end of the model run ||||
| Integration of affiliated packages | [[Affiliated-Packages]] | |||

