# Shadow pricing
  - Implementation done 
  - Includes both CT-RAMP (multiplier) and DaySim (additive) calculation method, see [here](https://github.com/ActivitySim/activitysim/blob/shadow/activitysim/abm/tables/shadow_pricing.py#L261)
  - Example [config file](https://github.com/ActivitySim/activitysim/blob/shadow/example/configs/shadow_pricing.yaml)
  - Runtimes for 10 iterations:

```
school_location : 937.825 seconds (15.6 minutes)
workplace_location : 2038.713 seconds (34.0 minutes)
```
  - Resulting are converging for 100% sample
  - Still need to update documentation

# Individual value of time
  - Added as initialize household and person table expressions
  - See [annotate_households.csv](https://github.com/ActivitySim/activitysim/blob/shadow/example/configs/annotate_households.csv), [annotate_persons_after_hh.csv](https://github.com/ActivitySim/activitysim/blob/shadow/example/configs/annotate_persons_after_hh.csv), [settings file](https://github.com/ActivitySim/activitysim/blob/shadow/example/configs/settings.yaml#L114)
  - Updated downstream expressions such as tour_mode_choice_annotate_choosers_preprocessor.csv
  - Still need to update documentation   

# Verification
  - Still waiting on full TM1 example setup and code from @Lisa
