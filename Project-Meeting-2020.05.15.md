## Task 1 Project Management ([milestone](https://github.com/ActivitySim/activitysim/milestone/23))
  - Discuss Phase 6 scoping and ranking [here](https://docs.google.com/spreadsheets/d/1wB_8HGpmtXL9vvysYdEItYyVMvw73r9FuRH3P-_bfEo/edit?usp=sharing)
  - FYI, SEMCOG 100% sample single process run works but multiprocessing seems to have an issue that we're investigating

## Task 9 Estimation Mode ([milestone](https://github.com/ActivitySim/activitysim/milestone/27))
  - Cleaning-up implementation, including some small issues in expressions revisions, improvements to settings for saving logsums, expression tracing, etc.
  - Starting user documentation, see new [flow chart](https://github.com/RSGInc/activitysim/blob/develop/docs/images/estimation_example.jpg) of process
  - Leaner/cleaner data model happening as well
    - Can now identify input fields to keep on load and many in the example are not needed so the table sizes will be smaller, which means less disk space for the pipeline and the ability to fit more households in RAM
    - Pipeline steps with "_" can be run without writing to the disk as well, which means it can run a bit faster and use less disk space
  - FYI, setting up functionality for SEMCOG so this is helping identify improvements