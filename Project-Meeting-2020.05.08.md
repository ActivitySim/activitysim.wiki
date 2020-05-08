## Task 1 Project Management ([milestone](https://github.com/ActivitySim/activitysim/milestone/23))
  - Discuss Phase 6 scoping and ranking [here](https://docs.google.com/spreadsheets/d/1wB_8HGpmtXL9vvysYdEItYyVMvw73r9FuRH3P-_bfEo/edit?usp=sharing)
  - Fixed TravisCI so test system works again since GitHub migrated to a new TravisCI setup
  - Pulled some small fixes for SEMCOG in this [PR](https://github.com/ActivitySim/activitysim/pull/319)
  - The Berkeley/LBL [BEAM](http://beam.lbl.gov/) project is now running ActivitySim for Austin.  I suggested they share their work with the team once they are ready.

## Task 6 Model Developer Tutorial ([milestone](https://github.com/ActivitySim/activitysim/milestone/21))
  - Continued work on the [Jupyter notebook recipes](https://github.com/RSGInc/activitysim/tree/develop/notebooks)
  - Starting on an improvement to the command line interface (cli) for estimation example distribution (see next item)

## Task 9 Estimation Mode ([milestone](https://github.com/ActivitySim/activitysim/milestone/27))
  - All tour models updated, see estimation example [setting.yaml](https://github.com/RSGInc/activitysim/blob/develop/activitysim/examples/example_estimation/configs/estimation.yaml)
  - Need to improve example distribution since estimation needs a bigger example than the mini example in order to produce reasonable estimates.  Here's the basic plan:
    - cli can get example data from a new activitysim data repo
      - Mini 25 zone example (included in the software repo)
      - SF county 190 zone example (required for estimation)
      - Full scale example
      - Multizone example data
    - Move these data sets off of the mtc box account
    - Add a create argument to get a certain data set from the new repo
  - Need to update example notebooks to run the EDB creation code
  - Need to add tests and user documentation

## Task 3 Two Zones ([milestone](https://github.com/ActivitySim/activitysim/milestone/25))
  - Created [example test data](https://github.com/RSGInc/activitysim/blob/develop/notebooks/two_and_three_zone_example_data.ipynb) to start with
  - Starting to work on this task now


