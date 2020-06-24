## Task 1 Project Management ([milestone](https://github.com/ActivitySim/activitysim/milestone/23))
  - Phase 6a draft scope and cost [here](https://docs.google.com/document/d/1c7HSfzKQSSyY20tYgYA-9G3xmOunYntzcmC1AzD5eyo/edit?usp=sharing) for discussion
  - @Partner review by 6/24, revision by 6/26
  - Plan to wrap up Phase 5 end of August, I'll confirm ok with @Bill
  - Phase 5 todos other than multiple zone systems
     - I need to work on the strategic plan
     - Now that the example distribution system is in place, I need to finish the tutorials, documentation updates and share with PMC for feedback
  - @Alex share link to ODOT input checker

## Task 3 Two Zones ([milestone](https://github.com/ActivitySim/activitysim/milestone/25))
  - Jeff almost done converting existing one zone system skims object to support one zone system or two zone system
  - Building it so few changes are required to the expressions for one zone or two zone system :-)
  - For nearby (microzone to microzone bike, walk distances/times) read an input ragged array and use the same skim expressions
  - If OD pair not found in the ragged array (e.g. the OD pair is far away, not nearby) then fall back to a skim of the same name
  - Again, building it so few changes are required to the expressions for one zone or two zone system :-)
  - Also updating transit access/egress cost expressions to use land use file input columns
  - @Add configurable blending type functionality to avoid cliff effects like DaySim 
  - Also added support for [multiple input skims files](https://github.com/ActivitySim/activitysim/issues/291)

## Task 9 Estimation Mode ([milestone](https://github.com/ActivitySim/activitysim/milestone/27))
  - Finished example distribution system [here](https://github.com/RSGInc/activitysim/pull/22), which uses the new [activitysim_resources](https://github.com/RSGInc/activitysim_resources) repository instead of the mtc box account
  - On RSG account since consortium account doesn't have [Git LFS](https://git-lfs.github.com).  We should add it, which requires a paid account.  @Ben/Joe follow-up with @Bill.
  - Need to updated the estimation example notebooks [here](https://github.com/RSGInc/activitysim/tree/develop/activitysim/examples/example_estimation/notebooks) to use distribution system.