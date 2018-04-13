# Joint Travel Models
  - implementation complete, see [design](https://github.com/ActivitySim/activitysim/wiki/Joint-Travel-Design) and [PR232](https://github.com/ActivitySim/activitysim/pull/232)
  - runtimes are reasonable, see [PR232](https://github.com/ActivitySim/activitysim/pull/232) comment
  - continued to implement sub-model table annotation pre-processors to help clean-up the data handling/expressions 
  - need to update documentation and then pull to master

# Stop Models
  - drafted stop model [design](https://github.com/ActivitySim/activitysim/wiki/Stop-Models-Design) based on MTC TM1 design
  - started on implementation of intermediate stop frequency
  - a key change from TM1 implementation is to switch from looping through Tour and Stop objects, to vectorized calculations on tour and trip DataFrames
  - plan to work on stop models for the next couple of months
    - Jeff will be on vacation a bit here and there as well
  - we need to keep track of [Design Issues] for when we begin to finalize/implement the example model 

# Project Management
  - SEMCOG reviewing [MOU](https://github.com/ActivitySim/activitysim/wiki/Agreements#agreement-among-partner-agencies) for signature
  - GFE for DBE participation is in the [proposal](https://github.com/ActivitySim/activitysim/wiki/Agreements#agreement-with-rsg), page 30