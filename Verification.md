## Target setup
The first step under [Task 4 Verification and Release](Phase-4-Scope-of-Work#task-4-verification-and-release) is to setup and run a target MTC TM1 model run for comparison purposes.  The TM1 setup used for verification is below:
  - [Source code](https://github.com/bstabler/travel-model-one/releases/tag/asim) snapshot for TM1 target 
  - [Build instructions](https://github.com/bstabler/travel-model-one/tree/1695e0025e3ea54c4f343feccdb64eb516d303e4/core) for building the mtc.jar CT-RAMP Java program
  - [Inputs and setup](https://resourcesystemsgroupinc-my.sharepoint.com/:f:/g/personal/ben_stabler_rsginc_com1/Ep7ZvXmHgk5DlihrhIig4AEB0R_Gr5dzdB0I_nsT1NgYqg?e=6gecav) to run the entire TM1 (not just the CT-RAMP Java program) (2015_06_002.zip)
  - [Scripts](https://github.com/ActivitySim/activitysim/tree/shadow/scripts) to convert TM1 data to ActivitySim format
  - [ActivitySim format inputs](https://resourcesystemsgroupinc-my.sharepoint.com/:f:/g/personal/ben_stabler_rsginc_com1/Ep7ZvXmHgk5DlihrhIig4AEB0R_Gr5dzdB0I_nsT1NgYqg?e=6gecav) (mtc_asim.h5, skims.omx)

## Target outputs, log files, and HH trace for a 10% sample
  - [0 shadow pricing iterations results](https://resourcesystemsgroupinc-my.sharepoint.com/:f:/g/personal/ben_stabler_rsginc_com1/Ep7ZvXmHgk5DlihrhIig4AEB0R_Gr5dzdB0I_nsT1NgYqg?e=6gecav) (tm1_0_sp_results.zip)
  - [3 shadow pricing iterations results](https://resourcesystemsgroupinc-my.sharepoint.com/:f:/g/personal/ben_stabler_rsginc_com1/Ep7ZvXmHgk5DlihrhIig4AEB0R_Gr5dzdB0I_nsT1NgYqg?e=6gecav) (tm1_3_sp_results.zip)

## Verification Progress

The following table tracks verification progress and clean-up todos by sub-module.  Sub-modules (except for accessibilities) were reviewed and verified by tracing the expression results for the same trace household in tm1 and asim.  Accessibilities is an aggregate model and therefore asim results were checked against tm1 results.

| **Sub-Model**                                 | **Status** |  **Issues** | **Status** |
|-----------------------------------------------|------------|-------------| -----------| 
| Accessibilities                               | Verified   | Everything looks fine.  Results match between tm1 and asim.             | Done | 
| Usual Work Location Sample                    | Reviewed   | Everything looks fine except 1) size variables needs to be scaled in expressions (like tm1, but maybe not DaySim?), 2) location_choice.py skim lookup is not correct since it is using (TAZ, alt_dest) but should be (TAZ_r,alt_dest).  The current version is always intrazonal.   |  Fixed |
| Usual Work Location                           | Reviewed   | Same as UWL sample.  Mode choice logsum values in tm1 and asim are is the same range for the sample set.  Sample correction factor in tm1 and asim are is the same range for the sample set.  Will review mode choice logsum expressions in more detail as part of the mode choice review.             | Fixed | 
| Usual School Location Sample                  | Reviewed   | Need to enable preschool kids            |  |
| Usual School Location                         | Reviewed   | Same as UWL     | Fixed |
| Auto Ownership                                | Reviewed   | Everything looks fine except 1) no individual hh eval trace file produced which is needed for easier debugging, 2) annotate_landuse needs to use RESACRE+CIACRE instead of TOTACRE, 3) workTourAutoTimeSavings not fully implemented.  Need to calculate the transit and walk UEC pages and then calculate the ratio measure.  See jppf\HouseholdAutoOwnershipModel.java.            | Fixed |
| Coordinated Daily Activity Pattern (CDAP)     | Reviewed   | Everything looks fine.  Alternative utilities in tm1 and asim match.  Need to better comment that usualWorkLocationIsHome and noUsualWorkLocation were never used in the original model and therefore are either commented out, set to 0, or just removed entirely         | Fixed |
| Mandatory Tour Freq                           | Reviewed    | Everything looks fine except 1) no individual hh eval trace file produced which is needed for easier debugging.   Alternative utilities in tm1 and asim match.           | Fixed |
| Mandatory Tour Departure Time And Duration    | Reviewed   | Everything looks fine except 1) needs mode choice logsum for tour departure and duration, 2) subsequent tour must start after previous tour expression            | Fixed |


## Aggregate Summaries

The following table tracks aggregate summaries by sub-module.

| **Sub-Model**                                 | **Status** |  **Issues** | **Status** |
|-----------------------------------------------|------------|-------------| -----------| 
| Accessibilities                               | Reviewed    | Looks good  | Done | 
| Value-of-time | Reviewed | Looks good            | Done |
| Work location | Reviewed | County to county flows are similar | Done |
| School location | Reviewed | Need to enable school choice for preschool kids |   |
| Shadow pricing| Reviewed | convergence and modeled size look good | Done |
| Auto ownership | Reviewed | Looks good | Done |
| CDAP  | Reviewed  | similar except for preschool kids | |
| Indiv mandatory tour freq | Reviewed | similar except for preschool kids| |
| Indiv mandatory tour departure and duration | Reviewed | match pretty well except for some differences in early versus late times for work |  |
| Joint tour freq matches | Reviewed | matches pretty well, except we have less tours | |
| Joint tour composition | Reviewed | matches pretty well, except we have less tours | |
| Joint tour distribution | Reviewed | matches pretty well, except we have less tours and less short distance tours | |
| Non-mandatory tour freq | Reviewed | does not match well, investigating | |
| Tour mode choice | Reviewed | matches reasonably ok, but there are too many tours because of the issue above | |