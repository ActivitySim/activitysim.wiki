# Agenda

- ORCA Removal [PR #654](https://github.com/ActivitySim/activitysim/pull/654)

  The core functionality of this work is "done" (ish), still need to write lots of documentation 
  to support the changes.  All CI tests now pass except estimation (which is broken for non-code reasons presently), 
  although an error was found in the 
  placeholder_sandag 3-zone model non-sharrow regression tests that required their re-generation.

- Ending the [activitysim_resources](https://github.com/ActivitySim/activitysim_resources) git monorepo.
  - One giant repo with 10's of GB of files from multiple agencies is inconvenient to manage.
  - Tracking data changes in Git (even with LFS) is mostly unnecessary
  - Maybe replace with per-agency repos and/or S3 buckets or similar, possibly independently managed?  e.g. [activitysim-prototype-mtc](https://github.com/jpn--/activitysim-prototype-mtc)
  
- Website committee participation

# Key Questions

- _Do we want to continue to develop/maintain 3-zone model code?_
