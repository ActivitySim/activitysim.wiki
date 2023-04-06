# Agenda

- Do not upgrade to Pandas 2.0 yet. [#663](https://github.com/ActivitySim/activitysim/issues/663)
- ORCA Removal [PR #654](https://github.com/ActivitySim/activitysim/pull/654)
  - The core functionality of this work is "done" (ish), still need to write lots of documentation to support the changes.  All CI tests now pass except estimation (which is broken for non-code reasons presently), although an error was found in the placeholder_sandag 3-zone model non-sharrow regression tests that required their re-generation.
- Ending the [activitysim_resources](https://github.com/ActivitySim/activitysim_resources) git monorepo.
  - One giant repo with 10's of GB of files from multiple agencies is inconvenient to manage.
  - Tracking data changes in Git (even with LFS) is mostly unnecessary
  - When our monthly bandwidth is exhausted, users (including the CI testing) are locked out of the data until the next month
  - Maybe replace with per-agency repos and/or S3 buckets or similar, possibly independently managed?  e.g. [activitysim-prototype-mtc](https://github.com/jpn--/activitysim-prototype-mtc)


# Key Questions

- _Do we want to continue to develop/maintain 3-zone model code?_

  If no participating agency is planning on using this formulation, we should consider ending support for it ASAP to allow that time to be spent supporting other more useful things.

- _Is validation testing against TM2 results at scale a thing we want to do?_

  The BayDAG PR included a number of component level tests that are backed by comparisons against TM2 results at scale.  The datasets for these tests are large and it is unclear whether they can be supported in the CI package.