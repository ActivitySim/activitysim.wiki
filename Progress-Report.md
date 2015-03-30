This page will keep a (somewhat) up-to-date list of the status of completion for each model we're working on.  There will be a separate percentage completion for the code and for the variables, as some of the models have hundreds or even thousands of variables.  If something is a sufficiently complicated variable to calculate, I am considering that to be "code."

| Model Name  | CodePct | ModelPct | Notes |
|---|---|---|---|
| Auto Ownership  | 95%  | 99% | Missing "Auto Time Savings" variable
| Work Location  | 80% | 99% | Prototype for size terms but needs to move to core, need to add logsums here
| School Location  | 0% | 0% | Very similar to work location, so easy enough to copy to school location
| CDAP  | 80% | 0% | Matt is working on the code and should be done soon, spec not started
| Mandatory TourGen  | 90% | 99% | Perhaps unit test the "interpretation" of alternatives
| Non-mandatory TourGen  | 70% | 99% | Perhaps unit test the "interpretation" of alternatives, "residual window" is unimplemented, no joint tours variables, "has presence of" variables are not fully implemented, has 8 person types with same spec (~250 rows) so presumably is OK on model side
| Non-mandatory Location  |   |   |
| Mandatory Scheduling  |   |   |
| Non-mandatory Scheduling  |   |   |
| Tour Mode Choice  |   |   |
| Trip Mode Choice  | 0% | 0% | Very similar to tour mode choice so should have a good start here


###Other unfinished core tasks include:
* new dataframe interaction method
* Maybe move simulation framework to own repo
* implement simulated nested logit
* unit test 3D skims