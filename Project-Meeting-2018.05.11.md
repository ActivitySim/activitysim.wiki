# Stop models
  - Stop frequency and trip purpose [coding](https://github.com/ActivitySim/activitysim/commits/stops) done
  - Timing for full run on SD modeling server:
    - stop_frequency : 531.37 seconds (8.9 minutes)
    - trip_purpose : 99.178 seconds (1.7 minutes)
  - Starting on [trip destination choice](https://github.com/ActivitySim/activitysim/wiki/Stop-Models-Design#trip-destination-choice-sample)
    - The three steps have to be combined into one and chunked as a trio, since we need to compute the trip dests in trip_num order, updating the orig of next trip based on the dest of the prior trip

# Documentation / release
  - I still need to update the documentation and do a release soon for joint models + the stop models implemented so far

# Project admin
  - We've spent over 2/3rd of the current amendment budget; $50k remaining
  - We'll likely run out of funds in late June/early July
  - I suggest we start working on the next amendment
    - Here is the draft https://github.com/ActivitySim/activitysim/wiki/Phase-4-Scope-of-Work
    - Let's start with [multi-processing](https://github.com/ActivitySim/activitysim/wiki/Phase-4-Scope-of-Work#task-4-multi-processing)

