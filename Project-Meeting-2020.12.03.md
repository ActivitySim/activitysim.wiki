## 5b/6a Task 1 Project Management ([milestone](https://github.com/ActivitySim/activitysim/milestone/29))
  - ActivitySim.org domain renewal is up - should we pass it to AMPO to maintain?
  - Is it a good time to invite new partners to the calls?
  - FYI, RSG started on the SANDAG cross border model ActivitySim implementation and will be using 3 zones and TVPB

## 5b Task 2 Strategic Planning ([milestone](https://github.com/ActivitySim/activitysim/milestone/24))
  - @Joe setup doodle poll to discuss latest revisions

## 5b Task 10 Support for Three Zone Systems and TVPB ([milestone](https://github.com/ActivitySim/activitysim/milestone/28))
  - Multiprocessing working well
  - Now working on updating the documentation, example, verification
  - Here are some max maz-tap walk distance threshold tests for discussion

```
###### tap to maz distance cutoff sensitivity
 
# before doing any distance-base filtering, we use tap_lines to trip maz-tap pairs to the nearest tap served by tap_line
activitysim.core.los - trimmed maz_to_tap table maz_tap_walk.csv from 652057 to 109996 rows based on tap_lines
 
# it looks like there are only taps > 3 miles if the nearest tap is more than 3 miles away - sometime it can be quite far
activitysim.core.los - maz_to_tap table maz_tap_walk.csv max WALK_TRANSIT_DIST 14.64564393939394
 
### max_dist: 0 (i.e. no max_dist cutoff)
 
activitysim.core.los - trimmed maz_to_tap table maz_tap_walk.csv from 652057 to 109996 rows based on tap_lines
activitysim.core.los - maz_to_tap table maz_tap_walk.csv max WALK_TRANSIT_DIST 14.64564393939394
 
activitysim.core.tracing - Time to execute run_sub_simulations step mp_tvpb : 670.81 seconds (11.2 minutes)
activitysim.core.tracing - Time to execute run_sub_simulations step mp_mode_choice : 346.731 seconds (5.8 minutes)
INFO - Time to execute all models : 1394.708 seconds (23.2 minutes)
 
### max_dist: 3
 
activitysim.core.los - trimmed maz_to_tap table maz_tap_walk.csv from 652057 to 109996 rows based on tap_lines
activitysim.core.los - trimmed maz_to_tap table maz_tap_walk.csv from 109996 to 102059 rows based on max_dist 3
 
activitysim.core.tracing - Time to execute run_sub_simulations step mp_tvpb : 666.831 seconds (11.1 minutes)
activitysim.core.tracing - Time to execute run_sub_simulations step mp_mode_choice : 315.394 seconds (5.3 minutes)
INFO - Time to execute all models : 1299.45 seconds (21.7 minutes)
 
### max_dist: 2

activitysim.core.los - trimmed maz_to_tap table maz_tap_walk.csv from 652057 to 109996 rows based on tap_lines
activitysim.core.los - trimmed maz_to_tap table maz_tap_walk.csv from 109996 to 66661 rows based on max_dist 2

activitysim.core.tracing - Time to execute run_sub_simulations step mp_tvpb : 675.95 seconds (11.3 minutes)
activitysim.core.tracing - Time to execute run_sub_simulations step mp_mode_choice : 184.012 seconds (3.1 minutes)
INFO - Time to execute all models : 1227.788 seconds (20.5 minutes)
 
max_dist: 1:
 
activitysim.core.los - trimmed maz_to_tap table maz_tap_walk.csv from 652057 to 109996 rows
activitysim.core.los - trimmed maz_to_tap table maz_tap_walk.csv from 109996 to 32048 rows based on max_dist 1
 
activitysim.core.tracing - Time to execute run_sub_simulations step mp_tvpb : 672.937 seconds (11.2 minutes)
activitysim.core.tracing - Time to execute run_sub_simulations step mp_mode_choice : 99.481 seconds (1.7 minutes)
INFO - Time to execute all models : 1077.644 seconds (18.0 minutes)
```

## 6a Task 2 Complete Estimation Mode ([milestone](https://github.com/ActivitySim/activitysim/milestone/30))
  - Doyle now getting started on Newman's couple of items + refactoring the trip models

## 6a Task 3 Telecommute Model in Cooperation with SEMCOG ([milestone](https://github.com/ActivitySim/activitysim/milestone/31))
  - Updated the [Telecommute design](Telecommute) page based on our discussion last time
  - Plan to commit the draft example setup for programming to the repo for everyone to see as well

## 6a Task 8 Maintenance and Support ([milestone](https://github.com/ActivitySim/activitysim/milestone/36))
  - Discussed plan earlier this week for reconciling the various pull requests in order to release an updated version