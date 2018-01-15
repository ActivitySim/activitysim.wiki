## [Skim handling suitable for large set of skims](https://github.com/activitysim/activitysim/wiki/Phase-2-Scope-of-Work#task-3-skim-handling-suitable-for-large-set-of-skims)
* Ability to pre-load / cache all required skims now works and is checked-in to the master branch
* Pre-stacking (building a 3D array of skims from a list of 2D skims by time period) in order to save significant runtime and memory usage is checked-in as branch [stack-injectable](https://github.com/activitysim/activitysim/tree/stack-injectable)
* When solving the MNL model, the table of choosers is merged with the number of alternatives being considered and this can require too much RAM.  We added chunking within the MNL model and will try a full model run again.  This is being discussed [here](https://github.com/activitysim/activitysim/issues/61) and is branch [chunked-interaction_simulate](https://github.com/activitysim/activitysim/tree/chunked-interaction_simulate)

## Issues/bugs
* [Divide by zero in the density calculations](https://github.com/activitysim/activitysim/issues/81) bug fixed for now
* [Overloading of square bracket operator for skim referencing](https://github.com/activitysim/activitysim/issues/85) fixed for now.  We may eventually want to revise the usage of square bracket in expressions in order to make usage of them within the code more Python like.  

## Project management
* Bill has last invoice from RSG and will share with the partners
* Task 2 major deliverables are complete but will leave task open until after SANDAG's review of the Getting Started materials
* Jeff added feature requests for [logging](https://github.com/activitysim/activitysim/issues/87) and [restarting](https://github.com/activitysim/activitysim/issues/88)
* Team agreed to go ahead and implement logging since it will be helpful for working through the various issues we've encountered; this is the start of [Task 9](https://github.com/activitysim/activitysim/wiki/Phase-2-Scope-of-Work#task-9-tracing-choice-results-of-households-and-persons) tracing
* Continue to work through issues that arise and keep track of architecture design issues for a group discussion later this year

## Next Steps
* Run full model with chucking and report memory usage, runtimes, etc. if successful 
* Work on any issues we encounter
* Implement logging
