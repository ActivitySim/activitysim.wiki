# Agenda

- ORCA Removal [PR #654](https://github.com/ActivitySim/activitysim/pull/654)

  The core functionality of this work is "done" (ish), still need to write lots of documentation 
  to support the changes.  All CI tests now pass except estimation (which is broken for non-code reasons presently), 
  although an error was found in the 
  placeholder_sandag 3-zone model non-sharrow regression tests that required their re-generation.

  Deeper question than can be addressed today:  _Do we want to continue to develop/maintain 3-zone model code?_

- Ending the [activitysim_resources](https://github.com/ActivitySim/activitysim_resources) git monorepo.

  Replace with per-agency repos, possibly independently managed, e.g. [activitysim-prototype-mtc](https://github.com/jpn--/activitysim-prototype-mtc)
  
- Website committee participation
