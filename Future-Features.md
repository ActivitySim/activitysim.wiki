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
| (Capacity constrained) CBD parking location choice model |  |||
| OD demand matrix building at the end of the model run ||||
| Integration of affiliated packages | [[Affiliated-Packages]] | |||
| Passive data O/D shadow pricing | Drawing from work done with DaySim, add some O/D-district shadow prices into the destination choice model expression files and then develop a module that compares the distribution results to the (passive data generated) targets and adjusts the shadow prices between iterations.  These are not like ad hoc k-factors in old gravity models.  These are like constants in a mode choice model and they are estimated from data.  The required code is quite similar to the existing shadow pricing code.  In addition, we should think some more about criteria for and design of an optimal constant set. |  | ||