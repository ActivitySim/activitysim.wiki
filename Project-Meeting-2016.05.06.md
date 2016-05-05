## [Skim handling suitable for large set of skims](https://github.com/UDST/activitysim/wiki/Phase-2-Scope-of-Work#task-3-skim-handling-suitable-for-large-set-of-skims)
* Ability to pre-load / cache all required skims now works and is checked-in to the master branch
* Pre-stacking (building a 3D array of skims from a list of 2D skims by time period) in order to save significant runtime and memory usage is checked-in as branch [stack-injectable](https://github.com/UDST/activitysim/tree/stack-injectable)
* When solving the MNL model, the table of choosers is merged with the number of alternatives being considered and this can require too much RAM.  This is being discussed [here](https://github.com/UDST/activitysim/issues/61).  We'll need to make some revisions to make this work, so let's discuss ideas/options.

## Issues/bugs
* [Divide by zero in the density calculations](https://github.com/UDST/activitysim/issues/81) bug fixed
* [Overloading of square bracket operator for skim referencing](https://github.com/UDST/activitysim/issues/85) fixed for now

## Project management
* Jeff (@toliwaga) added feature requests for [logging](https://github.com/UDST/activitysim/issues/87) and [restarting](https://github.com/UDST/activitysim/issues/88)