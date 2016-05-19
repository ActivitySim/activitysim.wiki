[Large Scale Performance Test](https://github.com/UDST/activitysim/issues/61)
 - CDAP
     - Jeff (@toliwaga) implemented HH level chunking for the CDAP model
     - CDAP chunking is working, but CDAP model fails on full population; Jeff to investigate
 - NAs
     - Some choice models are resulting in all alternatives not available (see [#81](https://github.com/UDST/activitysim/issues/81))
     - Jeff temporarily fixed this by allowing the model to choose an alternative, even though all alternatives are NA
     - We need to log and exit the simulation when this actually occurs so we can track down the data/expression errors
 - Logging/tracing
     - We haven't started working on [logging](https://github.com/UDST/activitysim/issues/87), but we should, especially since we now need [tracing](https://github.com/UDST/activitysim/wiki/Phase-2-Scope-of-Work#task-9-tracing-choice-results-of-households-and-persons) to identify the bad data/expressions noted above.

Next Steps
 - Continue to track down and fix issues for a full model run; implement better logging