# Verification
  - We now have a complete TM1 setup and source for comparison, see the [verification](https://github.com/ActivitySim/activitysim/wiki/Verification) page
  - We re-built the asim example inputs using the same inputs
  - We ran asim with the same 10% sample of hhs above (using a new feature to specify the sample of hh ids)
  - We confirmed [accessibility](https://github.com/ActivitySim/activitysim/blob/master/activitysim/abm/models/accessibility.py) produces the same answers
  - It gets a lot more complicated with work/school location since it uses logsums and the random number sequence begins to matter
  - Next we're going to produce and review the same high level summaries as TM1's calibration to look for big issues.  See MTC's [calibration scripts](
https://github.com/bstabler/travel-model-one/tree/master/utilities/calibration) 
  - Also plan to review work / school location shadow pricing using the validation charts Joe and Guy shared and talk with Mark and Joel

# Outreach
  - Update on various TRB outreach items
  - Update from AMPO on administrative issues
  - Apps conference workshop scoping
  - [AMPO Planning & Tools Symposium](http://www.ampo.org/news-events/2019-ampo-planning-tools-training-symposium/)  (Minneapolis, MN – May 7 -9) submission?
  - I'll share some outreach related to linking ActivitySim with [matsim](https://www.matsim.org/) for a complete open source cloud-based model system 