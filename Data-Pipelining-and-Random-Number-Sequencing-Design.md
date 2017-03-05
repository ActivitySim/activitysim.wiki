## Scope of Work
  - [Data Pipelining](https://github.com/UDST/activitysim/wiki/Phase-3-Scope-of-Work#task-2-data-pipelining)
  - [Random Number Sequences](https://github.com/UDST/activitysim/wiki/Phase-3-Scope-of-Work#task-3-fix-random-number-sequences)

## Use Cases
  - Restartable model runs.  For example, we have a model with three sub-models A, B, and C.  Yesterday we ran sub-models A, B, and C and today we want to just run sub-model C with different settings.  We need to keep track of the state of the system after sub-models A and B are run since they are presumably inputs to sub-model C.  
  - We need to run a sub-model for a household, person, tour, trip, etc. and get the same random number draw regardless of the computer used, if other households are being simulated at the same time, or if inputs changed (i.e. it is a different scenario).  This means each household, person, and maybe even tour, trip gets its own stable random number sequencing.
  - We need as-stable-as-possible random number sequencing across scenarios and sample rates for households, persons, tours, trips, sub-models, etc.
  - We need stable random numbers with restartable data pipelining

## Design
  - Create our own framework so it can work with orca
  - We are reducing our dependency on orca, but not abandoning it since that would be too expensive
  - Orca tables are being saved to the datastore as pandas data frames and then being wrapped as orca tables on I/O
  - Each household, person, tour, trip, sub-model has a random number stream and offset.  For example, when the model runs sub-model A it uses the first offset, sub-model B uses the second offset, and sub-model C uses the third offset.  If we restart the model run at sub-model C, it sees in the datastore that sub-models A and B were run and that offsets 1 and 2 have already been used as well.
  - The offsets are by sub-model run order, not sub-model name; this is more flexible and avoids requiring an a priori dictionary


