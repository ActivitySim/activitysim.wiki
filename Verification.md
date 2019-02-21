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

This page maintains the percent complete for each MTC TM1 sub-model in the example.  There are separate percent completes for the code (including the completeness of the model specification/expressions), the documentation, and the tests.

| **Sub-Model**                                 | **Notes** | 
|-----------------------------------------------|-----------|
| Accessibilities                               | Zone      |         
| Usual Work Location Sample                    | Zone      | 
| Usual Work Location                           | Person    | 
| Usual School Location Sample                  | Person    | 
| Usual School Location                         | Person    |  
| Auto Ownership                                | Household |                                                                                                                                                                                                              
| Coordinated Daily Activity Pattern (CDAP)     | Household | 
| Mandatory Tour Freq                           | Person    | 
| Mandatory Tour Mode                           | Tour      | 
| Mandatory Tour Departure Time And Duration    | Tour      | 