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

The following table displays the work-in-progress verification status for each sub-module.  

| **Sub-module**                 | **Reviewed** | **Notes** | **Summaries** |
|--------------------------------|----------|--------|---------|
| compute_accessibility          |    x      | TM1 transit round trip path is available bug        |  [access.xlsx](verification/access.xlsx)        |
| value_of_time                |   x       |   | [vot.xlsx](verification/vot.xlsx)          |
| school_location                |   x       | grade school not shadow priced in TM1; all zones assume short walk to transit currently | [work-school-location.xlsx](verification/work-school-location.xlsx)          |
| workplace_location             |    x      | mode choice logsums and sample correction factors in the same range for the sample set.  Will review mode choice logsum expressions in more detail as part of the mode choice review.                | [work-school-location.xlsx](verification/work-school-location.xlsx), [work_county_flows.xlsx](verification/work_county_flows.xlsx)          |
| auto_ownership_simulate        |    x      |        |  [autos.xlsx](verification/autos.xlsx)       |
| free_parking                   |           |  in development; parking costs also missing in the model, but in development                  |                         |
| cdap_simulate                  |    x | TM1 cdap person participation (ranking) function to select non-workers and kids up to 5 is random whereas ASIM is not; TM1 grade school age bug added for now             |   [cdap.xlsx](verification/cdap.xlsx)       |
| mandatory_tour_frequency       |    x      |        | [imtf.xlsx](verification/imtf.xlsx)        |
| mandatory_tour_scheduling      |    x      |        | [mtdd.xlsx](verification/mtdd.xlsx)        |
| joint_tour_frequency           |    x      |        |  [jtf.xlsx](verification/jtf.xlsx)       |
| joint_tour_composition         |    x      |        | [jtour_comp.xlsx](verification/jtour_comp.xlsx)         |
| joint_tour_participation       |     x     |        | [jtour_comp.xlsx](verification/jtour_comp.xlsx)        |
| joint_tour_destination         |     x     |        |  [jtour_dist.xlsx](verification/jtour_dist.xlsx)       |
| joint_tour_scheduling          |    x      |        |  [joint-tdd.xlsx](verification/joint-tdd.xlsx)       |
| non_mandatory_tour_frequency   |    x      | TM1 indiv non-man tour freq extension not implemented      |  [nmtf.xlsx](verification/nmtf.xlsx)       |
| non_mandatory_tour_destination |    x      |        |  [nmtd_dist.xlsx](verification/nmtd_dist.xlsx)       |
| non_mandatory_tour_scheduling  |   x       |        |  [nm-tdd.xlsx](verification/nm-tdd.xlsx)        |
| tour_mode_choice_simulate      |    x      |        |  [tour_mode.xlsx](verification/tour_mode.xlsx)       |
| atwork_subtour_frequency       |    x      |        |  [atwork_tf.xlsx](verification/atwork_tf.xlsx)       |
| atwork_subtour_destination     |  x        |        |  [atwork_dist.xlsx](verification/atwork_dist.xlsx)        |
| atwork_subtour_scheduling      |  x        |        |  [atwork-tdd.xlsx](verification/atwork-tdd.xlsx)       |
| atwork_subtour_mode_choice     |   x       |        | [tour_mode.xlsx](verification/tour_mode.xlsx)        |
| stop_frequency                 |    x      |        | [tsf.xlsx](verification/tsf.xlsx)         |
| trip_purpose                   |   x       |        | [trip_purpose.xlsx](verification/trip_purpose.xlsx)        |
| trip_destination               |   x       |        | [trip_dist.xlsx](verificationtrip_dist.xlsx)          |
| trip_purpose_and_destination   |   x       |        |  [trip_purpose.xlsx](verification/trip_purpose.xlsx)       |
| trip_scheduling                |   x       |        |  [trip_depart.xlsx](verification/trip_depart.xlsx)       |
| trip_mode_choice               |   x       |        |  [trip_mode.xlsx](verification/trip_mode.xlsx)       |
