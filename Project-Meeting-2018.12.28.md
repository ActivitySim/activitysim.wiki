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
  - 
  
# Verification
  - still waiting on full TM1 example setup and code from @Lisa
