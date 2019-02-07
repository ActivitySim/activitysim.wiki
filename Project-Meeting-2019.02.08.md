# Verification
  - We now have a complete TM1 setup and source for comparison, see the [verification](https://github.com/ActivitySim/activitysim/wiki/Verification) page
  - We re-built the asim example inputs using the same inputs and updated the input build scripts
  - We ran asim with the same 10% sample of hhs (using a new feature to specify the sample of hh ids)
  - We've confirmed [accessibility](https://github.com/ActivitySim/activitysim/blob/master/activitysim/abm/models/accessibility.py) produces the same answers
  - It gets a lot more complicated with work/school location since it uses logsums
  - We're going to start by producing the same high level summaries as TM1's calibration, see MTC's [calibration](
https://github.com/bstabler/travel-model-one/tree/master/utilities/calibration)

# Outreach
  - matsim
  - Various outreach with friends
  - AMPO can accept international payments