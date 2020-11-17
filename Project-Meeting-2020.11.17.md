## Technical call
  - Update from Jeff on TVPB multiprocessing
  - Update from Ben on telecommute model spec
  - Update from Jeff Newman on interaction_simulate estimation recipe
    - https://github.com/ActivitySim/activitysim/issues/352#issuecomment-728013253
  - Update from Clint on ARC model via email:
    - We got the ARC multi-processor setup last week, and the run times came down from about 18 hours for the scheduling models to around 4 hours. We still haven’t tested the MTC multiprocessor run on a the same machine.
    - I have an outstanding pull request which encompasses two issues. The first is removing the hard-coded person types from CDAP. The second allows for time of day labels to be re-used in the settings.yaml file for different time intervals. In the case of ARC, this allows us to define the Evening skims for time periods just after midnight and just before midnight.
    - We are aiming to finalize the ARC modeling work in the next several days, and the pull requests for parking location choice and trip scheduling will be coming before the end of the month.
  - Update from Joe on the strategic plan revisions