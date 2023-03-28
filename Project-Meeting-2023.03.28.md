# Agenda

- Two Zone Profiling
- [PR #660](https://github.com/ActivitySim/activitysim/pull/660), or why we need to test much larger models

  The BayDAG pull request included a change in trip scheduling that alters the results of the model for certain corner cases. The change is not detectable in the current CI test suite, which only tests a very limited number of households and does not find many corner-case errors. (The upcoming refactoring includes infrastructure to rigorously test much larger subsets of models, which is how this was discovered. For the MTC test model, the change impacts the departure time of approximately 0.7% of all simulated trips.)
  
  This PR rolls back the model component to use the original logic by default, and allows users to upgrade to the revised logic by setting "logic_version: 2" in the model settings. If no logic level is set explicitly, a warning is emitted that "logic_version: 1" is implied, and that a future version of ActivitySim may default to logic version 2.

- ORCA Removal [PR #654](https://github.com/ActivitySim/activitysim/pull/654)

  The core functionality of this work is "done" (ish), still need to write lots of documentation 
  to support the changes.  All CI tests now pass except estimation (which is broken for non-code reasons presently), 
  although an error was found in the 
  placeholder_sandag 3-zone model non-sharrow regression tests that required their re-generation.

  Deeper question than can be addressed today:  _Do we want to continue to develop/maintain 3-zone model code?_

- Ending the [activitysim_resources](https://github.com/ActivitySim/activitysim_resources) git monorepo.

  Replace with per-agency repos, possibly independently managed, e.g. [activitysim-prototype-mtc](https://github.com/jpn--/activitysim-prototype-mtc)
  
- Website committee participation
