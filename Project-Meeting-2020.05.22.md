## Task 1 Project Management ([milestone](https://github.com/ActivitySim/activitysim/milestone/23))
  - Discuss Phase 6 scoping and ranking [here](https://docs.google.com/spreadsheets/d/1wB_8HGpmtXL9vvysYdEItYyVMvw73r9FuRH3P-_bfEo/edit?usp=sharing)
    - Plan to briefly share updates to task names, descriptions, coloring, and LOE
    - Plan for PMC to discuss tasks and then allocate funds
  - FYI, SEMCOG full sample multiprocessing setup is working and runs in about 2.5 hours with 16 processors.  Also added caching of skims for quick re-reading for model development.
  - We have a PopulationSim [PR](https://github.com/ActivitySim/populationsim/pull/123) that we should discuss.
  - Discuss ARC sub model naming [suggestion](https://github.com/ActivitySim/activitysim/issues/320) 

## Task 9 Estimation Mode ([milestone](https://github.com/ActivitySim/activitysim/milestone/27))
  - Mostly cleaned-up implementation, including some small issues in expressions based on SEMCOG project feedback
  - Working on example distribution system for including a more comprehensive set of examples with activitysim.  This is needed for estimation mode since we can't distribute a mini example and get reasonable estimation results.  Asim will add a command-line option to download various example sets, including the full data, into a user-specified directory that is fully configured and runnable out of the box.
  - Plan to update notebook with complete start to finish example