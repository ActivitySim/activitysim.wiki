# Joint Travel
  - Joint tour frequency, party composition, and person participation implemented. 
 See the [design](https://github.com/ActivitySim/activitysim/wiki/Joint-Travel-Design) for more info.
  - Corrected what appear to be a couple small bugs in the time windowing calculations.
  - Better separated some calculated fields that are used for multiple sub-models from fields used just for specific sub-models.
  - Joint tour primary destination choice, time-of-day choice, and tour mode choice are next and are similar to what has been previously implemented.
  - Will update end-user documentation once all models have been implemented and tested.
  - The person timetable is in the pipeline so all the availability, windowing, overlap, etc. stuff will be easier to debug in the future
  - Planning to finish this task around the end of the month.

# Updated Release
  - Last week posted to [PyPi](https://pypi.python.org/pypi/activitysim) version 0.5.2, which includes all performance, logging, and documentation updates to date.  
  - This was successfully run on the full-size example (all households and all skims for all implemented sub-models).

# Project Planning
  - An additional partner will be joining very soon
  - We're targeting to get joint travel and stop models done by June 30th
  - Assuming we stay on schedule, let's plan to discuss a scope, schedule, and budget for the 2nd half of 2018 in a couple months