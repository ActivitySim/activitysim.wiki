## Input Loading Step
  - We'd like to split out the input table loading into a new step
  - We'll add the input tables as filenames to the settings file
  - This will make it easier to customize the model for others
  - We can also move the orca dynamic columns into expression files
  - @Ben to start on this, based on what we're doing with the BCA and PopSim projects

## Parcel Buffering Step
  - @Stefan wants to build the existing DaySim parcel buffering procedures into ActivitySim
  - This will require a new sub-module, maybe activitysim.abm.models.buffering
  - It will need its own example/test, probably PSRC data
  - It will use the new input loading step
  - @PSRC to get started by forking repo

## Contributing PopulationSim
  - We're almost at the point where we could contribute the first working version of populationSim into ActivitySim
  - This will require a new sub-model, maybe activitysim.popsim
  - It will need its own example/test, probably MTC data to be consistent with the ABM example?  We're currently using the Corvallis-Albany-Lebanon region of Oregon as our test
  - It will use the new input loading step
  - We plan to fork the repo, add this, and issue a pull request
  - Anyone interested in setting up the MTC example to get started with it?

## SANDAG Multiple Zone System Support Improvements
  - Now that the populationSim work is slowing down, we're going to get back into this work
  - We're planning to speed up the pandas queries and formally integrate this in the code base
  - It will be under activitysim.core and the activitysim.abm example will be updated as well

## Project scheduling
  - Starting in a few weeks, Jeff will be halftime for the summer
  - We're planning to complete these tasks above and then start on logsums
  - We've talked about accelerated funding in the second half of the year - what's the status of this?