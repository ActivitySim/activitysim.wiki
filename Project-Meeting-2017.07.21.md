## Logsums
  - The [logsums branch](https://github.com/UDST/activitysim/tree/logsums) is largely complete
  - Work location choice and school location choice now include intelligent sampling and logsums
  - Required revisions to the entire chain of modules, as described [here](https://github.com/UDST/activitysim/wiki/Adding-Logsums) 
  - Both models also include intelligent sampling as well now, as described [here](https://github.com/UDST/activitysim/wiki/Adding-Logsums) 
  - Revised chunk_size setting to be smarter: it now specifies the number of values in chunk (total size), not just number of chunk rows
  - Improved handling of data type issues in low level dot operations and this significantly improved runtimes of all models 
  - Skipped using the mode_choice expression file since there is a bunch of pre-processing that doesn't apply to the logsums and instead created a logsums expression file for now; need to go back and fix this 
  - Tests implemented 
  - Need to test on full model setup
  - Need to update documentation since this is a major revision

## Project management
  - Updates on additional funding later this year
  - Wu replace Clint on the PMC
