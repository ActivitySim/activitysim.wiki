### Overview
Phase IV will be performed during FY1819, ending in June 2019, and will focus on multi-processing, shadow pricing, verification of model results and release of the initial version, support for two zone systems, and implementation support in two additional regions.

### Table of Contents
[Task 1: Project Management](#task-1-project-management)  
[Task 2: Multi-Processing](#task-2-multi-processing)  
[Task 3: Shadow Pricing](#task-3-shadow-pricing)  
[Task 4: Verification and Release](#task-4-verification-and-release)  
[Task 5: Support for Two Zone Systems](#task-5-support-for-two-zone-systems)  
[Task 6: Implementation Support for Two Regions](#task-6-implementation-support-for-two-regions)  

### Task 1: Project Management
  The purpose of this first task is to manage the overall project, including invoicing and conference calls with the project team, and coordination with the AMPO agency partners.  All deliverables, including meeting notes, software, tests, documentation, and issue tracking will be managed through GitHub.  UrbanLabs will twice review project progress and QA/QC select project deliverables, as identified by the AMPO partners.
  
**Deliverable(s):** *(Due 10 months from NTP)*
- Management of Bi-Weekly Meetings
- Pre- and Post-Meeting Notes
- Invoicing and Progress Reports
- Client Coordination
- QA/QC of Select Deliverables

[top](#table-of-contents)

### Task 2: Multi-Processing
The goal of this task is to revise ActivitySim to make use of multiple machine processors in order to reduce model run times. Currently, all ActivitySim procedures run in a single process. Within each sub-model, operations are chunked into reasonably sized chunks (for instance 5000 tours for choosing tour mode) in order to avoid creating data structures that are too big for the available memory. ActivitySim iterates through these chunks in a single process and accumulates the results.

In addition to iterating through the chunks, ActivitySim will concurrently operate on the chunks via multi-processing.  Python [multiprocessing](https://docs.python.org/2/library/multiprocessing.html) is likely to be used, as opposed to threading within a single process, because an AB model fits better with the multiprocessing design pattern. 
 Multiprocessing is a better approach when you need to do a lot of custom work within each process - data transformations, logging, tracing, expressions, building tours, etc.  In addition, threading within a single process is difficult in Python due to the [Global Interpreter Lock](https://wiki.python.org/moin/GlobalInterpreterLock) (GIL).  To multi-process an ActivitySim model run requires the following basic steps:
  - Randomly assign households into process groups
  - Create shared data structures across processes for read only data - skims, zone data, etc
  - Start concurrent model runs for each of the household process groups
  - Merge the results into one data pipeline at two spots in the model run - at the end of work and school location choice and at the end of the overall model
  - Restart process after work and school location choice since [shadow pricing](#task-3-shadow-pricing) requires data across households

We will begin by prototyping multi-processing for one sub-model, benchmarking the sub-model runtimes against the existing run, and discussing our findings with the AMPO partners.  We will then revise the full example to use the new framework, and the updated software will be described in the online documentation.

**Deliverable(s):** *(Due 2 months from NTP)*
  - Prototype Multi-Process Sub-Model
  - Integration of Multi-Processing into the entire ActivitySim example
  - Updated Example
  - Updated Documentation and Tests

[top](#table-of-contents)

### Task 3: Shadow Pricing
The goal of this task is to develop a shadow pricing module for the work and school destination choice models.  Shadow pricing is an iterative mechanism that works to match estimated workers and students in each zone to input employment and enrollment totals.  The calculated shadow prices are part of the destination choice model utilities and also output to a file so they can seed subsequent model runs in order to reduce run time.  Shadow pricing in MTC travel model one is done by destination choice size variable segment (work low income, work medium income, work high income, work very high income, university, school grade, school high), zone, and walk transit sub-zone market (no walk %, short walk %, long walk %). 

The ActivitySim Shadow Pricing module will provide the user with the optional ability to flexibly define a set of destination choice size terms by zone, segmented by purpose (eg. work by industry sector, school by school type), worker or student attributes (eg. income, age), and/or other geographies (school district boundaries). It will not include walk transit sub-zone markets since these are currently not in ActivitySim. The procedure will be implemented after multi-processing is added since shadow pricing requires summing data across processes (assuming processes process batches of households for example). Due to the iterative nature of the shadow pricing calculation, it will be implemented efficiently as possible. The module will include the ability to save results for input to subsequent model runs. The module will also include the ability to set iteration and convergence parameters, such as to iteratively update shadow prices up to a fixed number of times, or until a minimum threshold of destinations zones demonstrate a minimum performance criteria (eg. 95% of zones with more than 100 jobs are within +/- 5% relative to usual workplace destination choices).  We will revise the existing ActivitySim work and school destination choice sub-models to use the new shadow pricing code. The new procedures will be described in the online documentation.
   
**Deliverable(s):** *(Due 3 months from NTP)*
- Shadow Pricing Calculation Procedure and Interface
- Updated Work and School Destination Choice Sub-Models to Support Shadow Pricing
- Updated Documentation and Tests

**Comments**
 - ( JEF ) It always sort of bugged me that the shadow prices in CT-RAMP 1 were segmented by income and walk market. I am not sure why the code was designed this way but it seems like overkill, and could result in some very different prices for each segment, which isn't intuitively obvious. So I would suggest that you start simply, by calculating prices across zones. If there are convergence problems one can always add the segmentation later. ( Ben ) We'll do prices by purpose and zone for now, as noted above.
 - ( Joe ) What does transit subzones not being implemented mean for overall model system implementation? ( Ben ) It means we won't be segmenting zone demand into three submarkets - percent with short walk to transit, long walk to transit, and no walk to transit.  This means the initial version of the example will probably not forecast transit travel as well at the zone level.  We've decided to not implement this since it makes the code a mess and the multiple zone system approach used by MTC TM2, SANDAG, PSRC, and others is a better approach.
 - ( Joe ) Due to the iterative nature of shadow price calculation, I think it would be good to ensure that process is implemented efficiently. ( Ben ) Yes, as noted above.  

[top](#table-of-contents)

### Task 4: Verification and Release
The goal of this task is to continue to verify, and correct as needed, all implemented sub-models.  Consultant will work through the sub-models by comparing high level results to existing MTC TM1 calibration/validation summaries and will address significant issues in consultation with the PMC.  Consultant will update the source code, documentation, and tests as a result of any revisions.

**Deliverable(s):** *(Due 4 months from NTP)* 
 - Full Scale Example Model Run (All Zones, Skims, and Households) of All Implemented Sub-Models 
 - Tabular Comparisons of Model Results to Expected Results
 - Updated Source Code, Configuration Files, Documentation, and Tests
 - Tagged Initial Release

[top](#table-of-contents)

### Task 5: Support for Two Zone Systems
The goal of this task is to integrate comprehensive support for two zone system network level-of-service (see [partner zone systems](#partner-zone-systems)) into the ActivitySim framework.  In two zone system models, for example the PSRC and SFCTA models, trips are modeled from maz/parcel-to-maz/parcel and the network level-of-service zone system varies by mode:
  - auto - taz-to-taz skims
  - walk/bike/near auto - maz-to-maz for nearby zone pairs using path costs from an allstreets network
  - transit - taz-to-taz skims except for access/egress time, which comes from the maz/parcel file, which includes access distance by transit line-haul for each maz

In three zone system models, for example the SANDAG and MTC TM2 models, transit stop-to-stop skims + a set of nearby stops for each maz are used to do [transit virtual path building](Multiple-Zone-Systems-Design#transit-virtual-path-building) during a demand model run in order to build maz-to-maz transit impedance through the best access and egress stops. 
 Under a separate contract, support for three zone systems (minus transit virtual path building) was prototyped using the SANDAG ABM model inputs. 

The scope of this task is to integrate the prototyped three zone system implementation into a new one-or-two zone system example model for SANDAG.  This will include switching from the one-zone skims classes to the multi-zone NetworkLOS classes, updating logging, updating tracing, updating all expression files with spatial data, including logsums, updating tests, updating expected test results, and updating the documentation.  

See [Task 5](Phase-4-Scope-of-Work#task-5-implementation-support-for-two-regions) for how the SANDAG data will be slightly revised for the two zone system approach.  Full support for three zone systems (which adds transit virtual path building) may be done in a later phase of work.  The complete new example model will be tested and documented.

**Deliverable(s):** *(Due 6 months from NTP)*
  - Integration of Support for One or Two Zone System Models
  - Additional Full Scale Example
  - Updated Documentation and Tests

[top](#table-of-contents)

### Task 6: Implementation Support for Two Regions
The goal of this task is to initially setup two additional regions (ARC and SANDAG) as full-scale test examples in order to begin the transition from the existing models to ActivitySim-based models.  Consultant will assist the agency partners in preparing the input data and revising sub-model expression files as required.  The level of implementation at this point assumes the new regional models will use all the existing TM1 implemented sub-models, but key structural components such as modes and times-of-day will be localized.  Consultant will also re-factor the code in order to improve the flexibility for implementation in new regions as budget permits and as the PMC desires.  Consultant will update the source code, documentation, and tests as a result of any revisions.

For SANDAG, Consultant will assist SANDAG with developing procedures to code best transit stop by maz for each transit (line haul mode | skim set) in order to use the two zone system approach implemented in [Task 4](Phase-4-Scope-of-Work#task-4-two-zone-systems).  The planned approach is to add a best access/egress stop by transit path type to the input maz table, which will then be used for calculating transit path level-of-service. DaySim's maz input file (as used by PSRC and SFCTA) has attributes for distance to the nearest transit stop by path type (line-haul mode), but the new ActivitySim file for the SANDAG example will have a stop ID, and the distances will be looked up from additional input files + used to query the stop-to-stop transit skims.  See the SANDAG [Multiple Zone Systems Design](Multiple-Zone-Systems-Design) for more info.

**Deliverable(s):** *(Due 10 months from NTP)* 
 - Assistance with Preparing Full Scale Example Model Runs for the Two Additional Regions
 - Informal Comparisons of Model Results to Expected Results
 - Updated Source Code, Configuration Files, Documentation, and Tests

[top](#table-of-contents)


### Partner Zone Systems
| Region | TAZs  (1)    | TAZs + MAZs/parcels (2) | TAZs + MAZs/parcels + transit stops (3) | Notes                        |
|--------|-----------|---------------------|-------------------------------------|------------------------------|
| PSRC   |           | X                   |                                     | Transit IVT, etc from TAZ-to-TAZ skims.  Transit access/egress times looked up by sub-mode in the buffered MAZ/parcel file and represent time to nearest stop.            |
| SFCTA  |           | X                   |                                     | Transit IVT, etc from TAZ-to-TAZ skims.  Transit access/egress times looked up by sub-mode in the buffered MAZ/parcel file and represent time to nearest stop.           |
| MTC TM1|    X      |                     |                                     |             |
| MTC TM2|           |                     |  X                                  | Does [transit virtual path building](Multiple-Zone-Systems-Design#transit-virtual-path-building) during a model run to build MAZ to MAZ impedance through the best transit access and egress stops          |
| SANDAG |           |                     |  X                                  | Does [transit virtual path building](Multiple-Zone-Systems-Design#transit-virtual-path-building) during a model run to build MAZ to MAZ impedance through the best transit access and egress stops           |
| SEMCOG |    ?      |        ?             |            ?                         | Trip-based model uses TAZs          |
| ARC    |    X      |                     |                                     |             |

[top](#table-of-contents)