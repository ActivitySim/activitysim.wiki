## Data Pipelining and Random Number Sequencing
  - A PRNG object for each hh, person, tour type, trip type is using too much memory
  - @RSG - revising/testing to instead re-seed the PRNG on-the-fly; performance tests are promising so far
  - Models will then register with ActivitySim how many random numbers they might need and what type they are; see table of [max random numbers](https://github.com/activitysim/activitysim/wiki/Max-Random-Numbers) by TM1 sub-model
  - Created [create_simple_trips](https://github.com/activitysim/activitysim/blob/master/activitysim/defaults/models/create_trips.py) model step for better testing and modeling of trip data
  - Corrected sample sizes so random number usage is accurate [#158](https://github.com/activitysim/activitysim/issues/158)
  - Added random numbers to tracing [#162](https://github.com/activitysim/activitysim/issues/162)
  - @RSG - update documentation, including steps to add a new module (such as `create_simple_trips`)

## [Logsums](Phase-3-Scope-of-Work#task-4-logsums-in-utility-functions)
  - Started thinking about how to incorporate logsums, see [Adding Logsums](Adding-Logsums)
  - Plan to prototype revisions and report back to the team

## [Governance](Governance)
  - @Joe discuss updated Governance plan
  - Can we have a draft online by the TRB Planning Applications conference in May?

## Project Management
  - Created [Progress Report Phase 3](https://github.com/activitysim/activitysim/wiki/Progress-Report-Phase-3) based on the random numbers by sub-model table, since this is a better description of the model steps required to implement MTC TM1