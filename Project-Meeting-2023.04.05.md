# Agenda

- ORCA Removal [PR #654](https://github.com/ActivitySim/activitysim/pull/654)

  The core functionality of this work is "done" (ish), still need to write lots of documentation 
  to support the changes.  All CI tests now pass except estimation (which is broken for non-code reasons presently, see below), 
  although an error was found in the 
  placeholder_sandag 3-zone model non-sharrow regression tests that required their re-generation.

- Ending the [activitysim_resources](https://github.com/ActivitySim/activitysim_resources) git monorepo.
  - One giant repo with 10's of GB of files from multiple agencies is inconvenient to manage.
  - Tracking data changes in Git (even with LFS) is mostly unnecessary
  - When our monthly bandwidth is exhausted, users (including the CI testing) are locked out of the data until the next month
  - Maybe replace with per-agency repos and/or S3 buckets or similar, possibly independently managed?  e.g. [activitysim-prototype-mtc](https://github.com/jpn--/activitysim-prototype-mtc)
  
- Website committee participation

# Key Questions

- _Do we want to continue to develop/maintain 3-zone model code?_

  If no participating agency is planning on using this formulation, we should consider ending support for it ASAP to allow that time to be spent supporting other more useful things.
