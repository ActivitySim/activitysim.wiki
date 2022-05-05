# Vehicle Choice Model
Presentation:[vehicle_type_model_sensitivity_tests.pptx](https://github.com/ActivitySim/activitysim/files/8634605/vehicle_type_model_sensitivity_tests.pptx)
Pull request is ready for new. Sijia/WSP to conduct the code review.

## Validation, compare to NHTS
* Scenarios/data:
  * MTC Base – choosing fuel type, vehicle type, etc at the beginning
  * MTC Base  Probabilities – fuel type is chosen by probabilities (body type is a logit model)
  * NHTS for MTC 
  * NHTS for US 
* Results
  * Fuel type matches US under the Probabilities scenario because probabilities taken from full US data. If you want to implement the probabilities for you region, you may want to update for your region, instead of using the current US values.
  * You may want to calibrate for your region at the 20+ age category as there were mixed results there.
## Sensitivity tests
* Income
  * Tests include -50% and +50% income
  * Income interacts with the new purchase price and vehicle age terms
  * Higher income is fewer motorcycles, more cars and SUVs, more electric and hybrid vehicles
  * Changes to vehicle type and fuel type seem modest, we don’t have anything to validate whether it’s reasonable
  * More likely to purchase newer vehicles with higher income. Inflection point around 11 years old.
* Constants – MTC vs ATL
  * Logically differences between changes in constants and changes in body type, fuel type, and age
  * RSG provided estimation results, so you can see estimated values for different regions.
    * [NHTS_Vehicle_Type_Summary.xlsx](https://github.com/ActivitySim/activitysim/files/8635390/NHTS_Vehicle_Type_Summary.xlsx)
    * [ActivitySimVehTypeEstimation10.xlsx](https://github.com/ActivitySim/activitysim/files/8635393/ActivitySimVehTypeEstimation10.xlsx)
* Number of chargers per capita
  * Only one expression that has this term in it, only applies to electric vehicles (PEV and BEV)
  * Number of chargers are public or include private?? RSG to get back to Wu
  * Test doubled number of chargers
  * Increases PEV and BEV
  * Changes to age of vehicle are a little mixed, % differences aren’t that high
## Auto operating cost assumptions
* Sum of fuel cost plus maintenance, repair, tires
* Assumed $3.00 cost per gallon of fuel and calculated fuel cost by using the MPG field in vehicle type data
* Used AAA’s 2017 driving report for maintenance, repair, tire cost; varies by body types but not by age of the vehicle
* BLS report included average maintenance cost by age of vehicle, no clear trend from that data and couldn’t find anything else with more information
* Average came out to be close to the previous default (18.4 cents and 18.3 cents). Default still used for non-household vehicles (value used for households that don’t have a vehicle but could have access to a vehicle they don’t own).
* Documentation to be clear about where a user can update auto operating costs. For example, may want to update the $3.00 assumption to be higher in CA.
* There is an extra column in vehicle type data file, part of the configs for this model, includes auto operating cost field.

