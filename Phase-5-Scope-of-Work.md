# **DRAFT**

### Overview
Phase 5 will be performed during FY1920, ending in June 2020, and includes the following tasks, grouped into coordination, new features, and usability.

### Table of Contents
Coordination
[Task 1: Project Management](#task-1-project-management)  
[Task 2: Contribution Review](#task-2-contribution-review)  
New Features
[Task 3: Support for Two Zone Systems](#task-3-support-for-two-zone-systems)  
[Task 4: Support for Modeling TNCs](#task-4-support-for-modeling-tncs)  
[Task 5: Support for Modeling CAVs](#task-5-support-for-modeling-cavs)  
Usability 
[Task 6: Input Preparation Tools and Validation Checking](#task-6-input-preparation-tools-and-validation-checking)  
[Task 7: Output Summarization](#task-7-output-summarization)  
[Task 8: Integration of PopulationSim](#task-8-integration-of-populationsim)  
[Task 9: User Tutorial](#task-9-User-tutorial)  
[Task 10: Performance Tuning](#task-10-performance-tuning)  
[Task 11: Sensitivity Testing Assistance](#task-11-sensitivity-testing-assistance)  

### Task 1: Project Management
The purpose of this first task is to manage the overall project, including invoicing and conference calls with the project team, and coordination with the AMPO agency partners.  All deliverables, including meeting notes, software, tests, documentation, and issue tracking will be managed through GitHub.

**Deliverable(s):** *(Due XXX weeks from NTP)*
- Management of Bi-Weekly Meetings
- Pre- and Post-Meeting Notes
- Invoicing and Progress Reports
- Client Coordination

**Comments**
  - Generally looks good

[top](#table-of-contents)

### Task 2: Contribution Review
The purpose of this task is to coordinate and review contributions by others.  Contribution review and support will be done according to our [Contribution Review](https://github.com/ActivitySim/activitysim/wiki/Contribution-Review) guidelines.  In addition, since ActivitySim is to be a standardized model with options (both software and model development), we will develop a plan to share / maintain expression files across regions, with an eye toward potential software enhancements under the next work order.  The budget for contribution review and support cannot exceed the task budget.

**Deliverable(s):** *(Due XXX weeks from NTP)*
- A Plan to Share / Maintain Expression Files Across Regions
- Contribution Review and Support
- Management of Repository Resources

**Comments**
 - xxx

[top](#table-of-contents)

### Task 3: Support for Two Zone Systems
The purpose of this task is to integrate support for two zone system network level-of-service (see [partner zone systems](#partner-zone-systems)) into the ActivitySim framework.  In two zone system models, for example the PSRC and SFCTA models, trips are modeled from microzone/parcel-to-microzone/parcel and the network level-of-service zone system varies by mode:
  - Auto - zone-to-zone skims
  - Walk/bike/near auto - microzone-to-microzone for nearby zone pairs using path costs from an allstreets network
  - Transit - zone-to-zone skims except for access/egress time, which comes from the microzone/parcel file, which includes access distance by transit line-haul mode for each microzone

In three zone system models, for example the SANDAG and MTC TM2 models, transit stop-to-stop skims + a set of nearby stops for each microzone are used to do [transit virtual path building](Multiple-Zone-Systems-Design#transit-virtual-path-building) during a demand model run in order to build microzone-to-microzone transit impedance through the best access and egress stops.  Under a separate contract, support for three zone systems (minus transit virtual path building) was prototyped using the SANDAG ABM model inputs. 

The scope of this task is to integrate the prototyped three zone system software into activitysim and develop a new two zone system example model for the MTC TM1 example.  This will include switching from the one-zone skims classes to the multi-zone NetworkLOS (skims + related data files) classes, updating logging/tracing, updating all expression files with spatial data, including logsums, updating expected test results, and updating the documentation.  The model system will be able to operate at the microzone or zone level, and it will be possible to index into zone-skims using the zone IDs or other zone attributes (such as microzone ID if using microzones as well).  Full support for three zone systems (which adds transit virtual path building) may be done in a later phase of work.

For software testing, the MTC TM1 zone data will be copied to microzones as if there is a one-to-one correspondence.  In order to test the relationships between the different data structures, a few sample microzones will be re-assigned to different zones.  The full scale example model included with the project will essentially operate at the zone level, but with a few microzones for illustrative purposes.  The updated example model will be tested and documented.

**Deliverable(s):** *(Due XXX from NTP)*
  - Final Task Plan in the Wiki
  - Integration of Support for both One and Two Zone System Models
  - Additional Full Scale Example Test Setup
  - Verification of Results
  - Updated Documentation and Tests

**Comments**
 - Generally looks good
 - How do we validate this new feature? What does the example look like moving forward?

[top](#table-of-contents)

### Task 4: Support for Modeling TNCs
The purpose of this task is to add support for modeling Transportation Networking Company (TNC) vehicle availability.  The design of these features will likely be inspired by work done previously to add TNCs to DaySim and the MTC CT-RAMP model.

  - The existing tour and trip mode choice models will be updated with a new taxi\TNC nest. Both modes will use the toll-eligible HOV2 skims.  The drive transit nest will be updated to include TNC versus private auto as well.
  - The example model will be updated to explicitly consider Autonomous Vehicle (AV) ownership. The mode choice models will be updated to explicitly consider implications of AV ownership on mobility, such as less onerous in-vehicle time coefficients and reduced or free parking costs.
  - The auto ownership model will be extended to include an upper level choice between AV\non-AV.  The model will reflect assumptions regarding implications for number of autos owned based on whether vehicles are AV or not (e.g. AV ownership likely to reduce total number of autos owned), as well as income, household size, and other variables on AV ownership.  The tour and trip mode choice models may be updated to reflect AV assumptions such as:
    - Travelers in households with AV ownership will see reduced in-vehicle time as a result of increased comfort and safety of AVs.
    - Travelers in households with AV ownership can see lower or free parking costs as they have the option of parking their car in remote lots or sending their vehicle back home.
    - Travelers in households with AV ownership may be more likely to use their car for drive access to transit as they are able to send their car back home for parking.
    - Similarly, the TNC mode may be cheaper due to the elimination of labor as an input to the cost of TNC use. This would affect all travelers, not just those with AV ownership at a household level.
    - Travelers in households with AV ownership will have less stringent or no age restrictions for single-occupant vehicle use. 
    - Travelers in households with AV ownership but fewer vehicles than licensed drivers would be less likely to choose shared-ride modes since the same vehicle could be used for multiple SOV trips more efficiently.
  - All model expressions reflecting AV ownership assumptions will be implemented with a generic set of parameters (AV ownership constants, in-vehicle time modifiers, mode-specific constants, etc.) that can be easily modified in central model settings yaml files.

The model coefficients will be borrowed from previous development efforts and results of the updated full scale example model will be verified for reasonableness. **(What level of effort is expected for verifying the results of this new feature?  We'll need to generate some validation data as well since these features are not in the previous TM1 target data).**  The updated example model will be tested and documented.

**Deliverable(s):** *(Due XXX from NTP)*
  - Final Task Plan in the Wiki
  - Integration of Support for TNCs
  - Full Scale Example Test Setup
  - Verification of Results
  - Updated Documentation and Tests

**Comments**
 - Revise to be less prescriptive and more of a design, plan, and implement the core functionality we want task
 - Make sure to budget for building something, with a recognition that the budget may be too much or too little depending on the final plan 

[top](#table-of-contents)

### Task 5: Support for Modeling CAVs
The purpose of this task is to add support for modeling Connected and Autonomous Vehicles (CAVs).  The design of these features will likely be inspired by work done previously to add CAVs to DaySim and the MTC CT-RAMP model. 

  - The existing tour and trip mode choice models will be updated with a new taxi\TNC nest. Both modes will use the toll-eligible HOV2 skims.  The drive transit nest will be updated to include TNC versus private auto as well.
  - The example model will be updated to explicitly consider Autonomous Vehicle (AV) ownership. The mode choice models will be updated to explicitly consider implications of AV ownership on mobility, such as less onerous in-vehicle time coefficients and reduced or free parking costs.
  - The auto ownership model will be extended to include an upper level choice between AV\non-AV.  The model will reflect assumptions regarding implications for number of autos owned based on whether vehicles are AV or not (e.g. AV ownership likely to reduce total number of autos owned), as well as income, household size, and other variables on AV ownership.  The tour and trip mode choice models may be updated to reflect AV assumptions such as:
    - Travelers in households with AV ownership will see reduced in-vehicle time as a result of increased comfort and safety of AVs.
    - Travelers in households with AV ownership can see lower or free parking costs as they have the option of parking their car in remote lots or sending their vehicle back home.
    - Travelers in households with AV ownership may be more likely to use their car for drive access to transit as they are able to send their car back home for parking.
    - Similarly, the TNC mode may be cheaper due to the elimination of labor as an input to the cost of TNC use. This would affect all travelers, not just those with AV ownership at a household level.
    - Travelers in households with AV ownership will have less stringent or no age restrictions for single-occupant vehicle use. 
    - Travelers in households with AV ownership but fewer vehicles than licensed drivers would be less likely to choose shared-ride modes since the same vehicle could be used for multiple SOV trips more efficiently.
  - All model expressions reflecting AV ownership assumptions will be implemented with a generic set of parameters (AV ownership constants, in-vehicle time modifiers, mode-specific constants, etc.) that can be easily modified in central model settings yaml files.

The model coefficients will be borrowed from previous development efforts and results of the updated full scale example model will be verified for reasonableness. **(What level of effort is expected for verifying the results of this new feature?  We'll need to generate some validation data as well since these features are not in the previous TM1 target data).**  The updated example model will be tested and documented.

**Deliverable(s):** *(Due XXX from NTP)*
  - Final Task Plan in the Wiki
  - Integration of Support for CAVs
  - Full Scale Example Test Setup
  - Verification of Results
  - Updated Documentation and Tests

**Comments**
 - Revise to be less prescriptive and more of a design, plan, and implement the core functionality we want task
 - Make sure to budget for building something, with a recognition that the budget may be too much or too little depending on the final plan 

[top](#table-of-contents)

### Task 6: Input Preparation Tools and Validation Checking
The purpose of this task is to make it easier and less error prone to setup a new regional model implementation or scenario.  To begin the task, the project team will draft a list of features that may be added to ActivitySim.  Some initial ideas for improving input preparation and validation checking include:
  - Script input preparation tools to assist with data development
    - A Census [LEHD](https://lehd.ces.census.gov/) employment data to example model employment types by zone processor 
    - Better integrate PSRC's [Census Getter](https://github.com/psrc/census_getter) to process ACS data using expression files or develop similar types of input preparation tools
  - Formally integrate the script to convert the input CSV tables to an HDF5 file so the user can simply specify the CSV tables in the initialize step
  - When reading in inputs, the software will perform validation checks such as:
    - Each person belongs to a household, each household belongs to a microzone or zone, and each microzone belongs to a zone if applicable
    - Each expression file is well formed and there are no formatting or syntax errors
    - Each yaml file is well formed and there are no formatting or syntax errors
    - Each skim referenced in the expressions are in the input skim files
    - Check that every zone pair has a valid distance skim value
The list of features will be finalized in cooperation with the PMC.  The final set of features implemented will not exceed task budget.

**Deliverable(s):** *(Due XXX from NTP)*
  - Final Task Plan in the Wiki
  - Input Validation Checking
  - Full Scale Example Test Setup
  - Updated Documentation and Tests

**Comments**
  - xxx

[top](#table-of-contents)

### Task 7: Output Summarization
The purpose of this task is to make it easier and less error prone to summarize model results.  To begin the task, the project team will draft a list of features that may be added to ActivitySim.  Some initial ideas for improving output summarization include:
  - Table indexes will be added as columns to the output CSV files to make it easier to join the tables later
  - Key additional fields will be added to the output tables such as:
    - A sequential trip id in time and space by person in order to sort trips in chronological order.  This is important for passing the trips to a dynamic traffic assignment model.
    - Key travel data such as time, distance, and cost will be added to the tour and trip output tables via annotation expressions
  - A new reporting/visualization module will be added that produces tabular summaries, charts, and maps of results in an agreed upon format.
The list of features will be finalized in cooperation with the PMC.  The final set of features implemented will not exceed task budget.  Options for implementation technology will be discussed with the project team and finalized before implementation.  It is anticipated that project team members will share some ideas and tools to help the team formulate an approach.

**Deliverable(s):** *(Due XXX from NTP)*
  - Final Task Plan in the Wiki
  - Output Summarization Functionality
  - Full Scale Example Test Setup
  - Updated Documentation and Tests

**Comments**
  - xxx

[top](#table-of-contents)

### Task 8: Integration of PopulationSim
The purpose of this task is to formally integrate [PopulationSim](https://github.com/RSGInc/populationsim) into the consortium in order to maintain the tool moving forward.  Formal integration means transferring the repository from the current owner's GitHub account to ActivitySim's account, updating the PopulationSim user guide, updating activitysim.org, and updating any other resources such as the project wiki.  PopulationSim will remain a separate repository that depends on the activitysim package.  The existing ActivitySim repository, which currently contains [submodules](https://github.com/ActivitySim/activitysim/tree/master/activitysim) for core and abm, will remain intact.  At a later point in time, it may make sense to split the core and abm into their own packages, still under the ActivitySim GitHub organization account, but this is not required for contribution of PopulationSim to the consortium.  The final plan for migration of PopulationSim will be decided in cooperation with the PMC before execution.

**Deliverable(s):** *(Due XXX weeks from NTP)*
  - Final Migration Plan in the Wiki
  - Updated Project Resources

**Comments**
  - xxx

[top](#table-of-contents)

### Task 9: User Tutorial
The purpose of this task is to add a tutorial on setting up, running, and analyzing the results of ActivitySim modeling scenarios.  The tutorial will include example data for the user to use.  The draft tutorial outline is below, and will be finalized with the PMC before being implemented.
  - What is activity-based modeling and why do we do it?
  - What are the core components of an activity-based model?
  - Setting up and running a base model
  - Setting up and running an alternative scenario
  - Comparing results
  - Next steps and further reading

**Deliverable(s):** *(Due XXX weeks from NTP)*
  - Final Tutorial Outline in the Wiki
  - Tutorial Added to the User Guide
  - Tutorial Example Test Setup
  - Updated Documentation and Tests

**Comments**
  - Generally looks good

[top](#table-of-contents)

### Task 10: Performance Tuning
Quick activity-based model runtimes are critical for model relevance in the transportation planning process.  The purpose of this task is to tune runtime performance by investigating and implementing strategies to improve performance and to better document memory footprint needs and hardware requirements under typical use.  The task includes four steps:
  - Profiling of the single and multi-threaded implementation to identify potential issues and areas of improvement
  - Improvements to the existing code, such as possibly replacing costly string operations with faster categorical data operations
  - Machine tuning optimizations research such as the setting used with the [Intel MKL](https://software.intel.com/en-us/mkl), which is used by the Anaconda pandas and numpy distribution
  - Documentation updates

The expected improvements in runtime are unknown at this time and will be better understood after completing the profiling exercise and experimenting with some ideas for improvements.

**Deliverable(s):** *(Due XXX weeks from NTP)*
  - Final Task Plan in the Wiki
  - Improved Source Code
  - Full Scale Example Test Setup
  - Updated Documentation and Tests

**Comments**
  - Generally looks good

[top](#table-of-contents)

### Task 11: Sensitivity Testing Assistance
The purpose of this task is to assist consortium team members with sensitivity testing the example models in order to identify and revise any unexpected behaviors.  The level of support will not exceed task budget.  

**Deliverable(s):** *(Due XXX weeks from NTP)*
  - Assistance with Sensitivity Testing
  - Assistance with Revisions to Expression Files
  - Updates to the Expected Test Results If Needed

**Comments**
  - xxx

[top](#table-of-contents)

### Partner Zone Systems
| Region | TAZs  (1)    | TAZs + MAZs/parcels (2) | TAZs + MAZs/parcels + transit stops (3) | Notes                        |
|--------|-----------|---------------------|-------------------------------------|------------------------------|
| PSRC   |           | X                   |                                     | Transit IVT, etc from TAZ-to-TAZ skims.  Transit access/egress times looked up by sub-mode in the buffered MAZ/parcel file and represent time to nearest stop.            |
| SFCTA  |           | X                   |                                     | Transit IVT, etc from TAZ-to-TAZ skims.  Transit access/egress times looked up by sub-mode in the buffered MAZ/parcel file and represent time to nearest stop.           |
| MTC TM1|    X      |                     |                                     |             |
| MTC TM2|           |                     |  X                                  | Does [transit virtual path building](Multiple-Zone-Systems-Design#transit-virtual-path-building) during a model run to build MAZ to MAZ impedance through the best transit access and egress stops          |
| SANDAG |           |                     |  X                                  | Does [transit virtual path building](Multiple-Zone-Systems-Design#transit-virtual-path-building) during a model run to build MAZ to MAZ impedance through the best transit access and egress stops           |
| SEMCOG |          |                     |                                     | Trip-based model uses TAZs          |
| ARC    |    X      |                     |                                     |             |
| ODOT   |          |                     |   X                                  | Does [transit virtual path building](Multiple-Zone-Systems-Design#transit-virtual-path-building) during a model run to build MAZ to MAZ impedance through the best transit access and egress stops           |
| MetCouncil   |   X       |                     |                                     |             |

[top](#table-of-contents)