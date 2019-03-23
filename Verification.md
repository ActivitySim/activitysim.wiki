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

The following table displays the verification status for each sub-module.

| **sub-module**                 | **reviewed** | **notes** | **summary** |
|--------------------------------|----------|--------|---------|
| compute_accessibility          |    x      | aggregate model, matches after fixing tm1 transit round trip path is available bug        |  [access.xlsx](verification/access.xlsx)        |
| value_of_time                |   x       |   | [vot.xlsx](verification/vot.xlsx)          |
| school_location                |   x       | need to turn on preschool kids | [work-school-location.xlsx](verification/work-school-location.xlsx)          |
| workplace_location             |    x      | mode choice logsums in the same range for the sample set.  Sample correction factors in the same range for the sample set.  Will review mode choice logsum expressions in more detail as part of the mode choice review.                | [work-school-location.xlsx](verification/work-school-location.xlsx), [work_county_flows.xlsx](verification/work_county_flows.xlsx)          |
| auto_ownership_simulate        |    x      |        |  [autos.xlsx](verification/autos.xlsx)       |
| cdap_simulate                  |    x      |        |   [cdap.xlsx](verification/cdap.xlsx)       |
| mandatory_tour_frequency       |    x      |        |         |
| mandatory_tour_scheduling      |    x      |        |         |
| joint_tour_frequency           |    x      |        |         |
| joint_tour_composition         |    x      |        |         |
| joint_tour_participation       |    x      |        |         |
| joint_tour_destination         |     x     |        |         |
| joint_tour_scheduling          |    x      |        |         |
| non_mandatory_tour_frequency   |    x      |        |         |
| non_mandatory_tour_destination |    x      |        |         |
| non_mandatory_tour_scheduling  |   x       |        |         |
| tour_mode_choice_simulate      |    x      |        |         |
| atwork_subtour_frequency       |          |        |         |
| atwork_subtour_destination     |          |        |         |
| atwork_subtour_scheduling      |          |        |         |
| atwork_subtour_mode_choice     |          |        |         |
| stop_frequency                 |          |        |         |
| trip_purpose                   |          |        |         |
| trip_destination               |          |        |         |
| trip_purpose_and_destination   |          |        |         |
| trip_scheduling                |          |        |         |
| trip_mode_choice               |          |        |         |



| Indiv mandatory tour freq | Reviewed | similar except for preschool kids| |
| Indiv mandatory tour departure and duration | Reviewed | match pretty well except for some differences in early versus late times for work |  |
| Joint tour freq matches | Reviewed | matches pretty well, except we have less tours | |
| Joint tour composition | Reviewed | matches pretty well, except we have less tours | |
| Joint tour distribution | Reviewed | matches pretty well, except we have less tours and less short distance tours | |
| Non-mandatory tour freq | Reviewed | does not match well, investigating | |
| Tour mode choice | Reviewed | matches reasonably ok, but there are too many tours because of the issue above | |