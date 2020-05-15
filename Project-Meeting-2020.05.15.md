## Task 1 Project Management ([milestone](https://github.com/ActivitySim/activitysim/milestone/23))
  - Discuss Phase 6 scoping and ranking [here](https://docs.google.com/spreadsheets/d/1wB_8HGpmtXL9vvysYdEItYyVMvw73r9FuRH3P-_bfEo/edit?usp=sharing)
  - FYI, SEMCOG full sample single process run works but we're investigating a multiprocessing issue

## Task 9 Estimation Mode ([milestone](https://github.com/ActivitySim/activitysim/milestone/27))
  - Cleaning-up implementation, including some small issues in expressions revisions, improvements to settings for saving logsums, expression tracing, etc.
  - Starting user documentation, see new [flow chart](https://github.com/RSGInc/activitysim/blob/develop/docs/images/estimation_example.jpg) of process that I can explain today
  - Leaner/cleaner data model improvements happening as well
    - Can now identify input fields to keep on load and many in the example are not needed so the table sizes are smaller, which means less disk space for the pipeline and the ability to fit more households in RAM, which should help with runtime
    - Pipeline steps with underscore at the beginning of their name can be run without writing to the disk as well, which means it can run a bit faster and use less disk space
  - FYI, setting up functionality for SEMCOG so this is helping identify improvements