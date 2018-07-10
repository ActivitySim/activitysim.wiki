### Overview
Phase IV will be performed during FY1819, ending in June 2019, and will focus on multi-processing, shadow pricing, integration of two zone system support, support for initial implementation in two regions, and verification of model results and remaining fixes.

### Table of Contents
[Task 1: Project Management](#task-1-project-management)  
[Task 2: Multi-Processing](#task-2-multi-processing)  
[Task 3: Shadow Pricing](#task-3-shadow-pricing)  
[Task 4: Two Zones Systems](#task-4-two-zone-systems)  
[Task 5: Implementation Support for Two Regions](#task-5-implementation-support-for-two-regions)  
[Task 6: Verification and Remaining Fixes](#task-6-verification-and-remaining-fixes)  

### Task 1: Project Management
  The purpose of this first task is to manage the overall project, including invoicing and conference calls with the project team, and coordination with the AMPO agency partners.  All deliverables, including meeting notes, software, tests, documentation, and issue tracking will be managed through GitHub.  UrbanLabs will twice review project progress and QA/QC select project deliverables, as identified by the AMPO partners.
  
**Deliverable(s):** *(Due 52 weeks from NTP)*
- Management of Bi-Weekly Meetings
- Pre- and Post-Meeting Notes
- Invoicing and Progress Reports
- Client Coordination
- QA/QC of Select Deliverables

**Comments**
 - xxxx

[top](#table-of-contents)

### Task 2: Multi-Processing
The goal of this task is to revise ActivitySim to make use of multiple machine processors in order to reduce model run times. Currently, all ActivitySim procedures run in a single process. Within each sub-model, operations are chunked into reasonably sized chunks (for instance 5000 tours for choosing tour mode) in order to avoid creating data structures that are too big for the available memory. ActivitySim iterates through these chunks in a single process and accumulates the results.

In addition to iterating through the chunks, ActivitySim will concurrently operate on the chunks via multi-processing.  Python [multiprocessing](https://docs.python.org/2/library/multiprocessing.html) is likely to be used, as opposed to threading within a single process due to Python's Global Interpreter Lock (GIL).  To multi-process an ActivitySim model run requires the following basic steps:
  - Randomly assign households into process groups
  - Create shared data structures across processes for read only data - skims, zone data, etc
  - Start concurrent model runs for each of the household process groups
  - Merge the results at the end into one data pipeline

We will then prototype multi-threading/processing for one sub-model,  selected based on benchmarking of individual sub-model runtimes, and share our findings with the AMPO partners. Upon selection of an approach, we will revise the example to use the new framework, and the updated software will be described in the online documentation.

**Deliverable(s):** *(Due 12 weeks from NTP)*
  - Prototype Multi-Process Sub-Model
  - Integration of Multi-Threading/Processing into the entire ActivitySim example
  - Updated Example
  - Updated Documentation and Tests

**Comments**
 - (Wu) Is this only a prototype or the whole system will be multi-threaded after the partners approve the prototype?
 - (Ben) Yes, this will be the whole system

[top](#table-of-contents)

### Task 3: Shadow Pricing
The goal of this task is to develop a shadow pricing module for the mandatory destination choice models.  Shadow pricing is an iterative mechanism that works to match estimated workers and students in each zone to input employment and enrollment totals.  The calculated shadow prices are part of the destination choice model utilities and also output to a file so they can seed subsequent model runs in order to reduce run time.  Shadow pricing in MTC travel model one is done by destination choice size variable segment (work low income, work medium income, work high income, work very high income, university, school grade, school high), zone, and walk transit sub-zone market (no walk %, short walk %, long walk %). 

The ActivitySim Shadow Pricing module will provide the user with the optional ability to flexibly define a set of destination choice size terms by zone, segmented by purpose (eg. work by industry sector, school by school type), worker or student attributes (eg. income, age), and/or other geographies (school district boundaries). It will not include walk transit sub-zone markets since these are currently not in ActivitySim. The procedure will be implemented after multi-threading/processing is added to ActivitySim since shadow pricing requires summing data across threads/processes (assuming threads/processes process batches of households for example). Due to the iterative nature of the shadow pricing calculation, it will be implemented efficiently as possible. The module will include the ability to save results for input to subsequent model runs. The module will also include the ability to set iteration and convergence parameters, such as to iteratively update shadow prices up to a fixed number of times, or until a minimum threshold of destinations zones demonstrate a minimum performance criteria (eg. 95% of zones with more than 100 jobs are within +/- 5% relative to usual workplace destination choices).  We will revise the existing ActivitySim mandatory destination choice sub-models to use the new shadow pricing code. The new procedures will be described in the online documentation.
   
**Deliverable(s):** *(Due 16 weeks from NTP)*
- Shadow Pricing Calculation Procedure and Interface
- Updated Mandatory Destination Choice Sub-Models to Use Shadow Pricing Module
- Updated Documentation and Tests

**Comments**
 - ( JEF ) It always sort of bugged me that the shadow prices in CT-RAMP 1 were segmented by income and walk market. I am not sure why the code was designed this way but it seems like overkill, and could result in some very different prices for each segment, which isn't intuitively obvious. So I would suggest that you start simply, by calculating prices across zones. If there are convergence problems one can always add the segmentation later. ( Ben ) We'll do prices by purpose and zone for now, as noted above.
 - ( Joe ) What does transit subzones not being implemented mean for overall model system implementation? ( Ben ) It means we won't be segmenting zone demand into three submarkets - percent with short walk to transit, long walk to transit, and no walk to transit.  This means the initial version of the example will probably not forecast transit travel as well at the zone level.  We've decided to not implement this since it makes the code a mess and the multiple zone system approach used by MTC TM2, SANDAG, PSRC, and others is a better approach.
 - ( Joe ) Due to the iterative nature of shadow price calculation, I think it would be good to ensure that process is implemented efficiently. ( Ben ) Yes, as noted above.  

[top](#table-of-contents)

### Task 4: Two Zone Systems
The goal of this task is to integrate support for two zone system network level-of-service (see table below) into the ActivitySim framework. Under a separate contract, support for three zone system was prototyped using the SANDAG ABM model inputs. This task will involve completing the prototype implementation of the current Activitysim model system for the SANDAG region, and then using this to complete the implementation of the multiple zone system functionality.  Alternatively, MTC Travel Model 2 information, which is also available for multiple zone systems could be use to implement Activitysim.  It would then be necessary to revise all ActivitySim core components and example sub-models to make use of the multiple zone systems network level-of-service information, including the simplified transit virtual path building implemented in the prototype. The complete example will be branched and updated, tested, and documented since the results may be significantly different from the validated results in Task 2.

## Zone Systems in Use
| Region | TAZs  (1)    | TAZs + MAZs/parcels (2) | TAZs + MAZs/parcels + transit stops (3) | Notes                        |
|--------|-----------|---------------------|-------------------------------------|------------------------------|
| PSRC   |           | X                   |                                     | Transit IVT, etc from TAZ-to-TAZ skims.  Transit access/egress times looked up by sub-mode in the buffered MAZ/parcel file and represent time to nearest stop.            |
| SFCTA  |           | X                   |                                     | Transit IVT, etc from TAZ-to-TAZ skims.  Transit access/egress times looked up by sub-mode in the buffered MAZ/parcel file and represent time to nearest stop.           |
| MTC TM1|    X      |                     |                                     |             |
| MTC TM2|           |                     |  X                                  | Does [transit virtual path building](Multiple-Zone-Systems-Design#transit-virtual-path-building) during a model run to build MAZ to MAZ impedance through the best transit access and egress stops          |
| SANDAG |           |                     |  X                                  | Does [transit virtual path building](Multiple-Zone-Systems-Design#transit-virtual-path-building) during a model run to build MAZ to MAZ impedance through the best transit access and egress stops           |
| SEMCOG |    ?      |        ?             |            ?                         | Trip-based model uses TAZs          |
| ARC    |    X      |                     |                                     |             |


**Deliverable(s):** *(Due 52 weeks from NTP)*
  - Integration of Support for Multiple Zone Systems into ActivitySim
  - Updated Example
  - Updated Documentation and Tests

**Comments**
 - (Wu) Is this based on MTC Model 1?  If so, how does it work, considering MTC Model 1 doesn't have micro zones?
 - (Ben) We will convert, as best we can, the existing TM1 skims to microzone, TAZ, and TAP level skims for testing the updates.  We will not create any new Cube network procedures since this is beyond the scope of this effort.  
 - (Joe) This task as previously written didn't seem to make sense to me.  Rather than spending a bunch of time trying to generate a fake multi-zone dataset we’ll never use again, I think we should only do this extend / build upon the prototyping work on SANDAG data, or implement using MTC TM2 data (which I think uses multiple zones).

[top](#table-of-contents)

### Task 5: Implementation Support for Two Regions
The goal of this task is to setup two regions as test examples in order to begin the transition from the existing models to ActivitySim-based models.  Consultant will assist the agency partners in preparing all the input data and revising sub-model expression files as required.  The level of implementation at this point assumes the existing sub-models will be used, but key structural components such as available modes will be revised.  Consultant will also re-factor/organize the file/folder setup as needed in order to improve the separation of concerns as budget permits and as the PMC desires.  Consultant will update the source code, documentation, and tests as a result of any revisions to the framework.

**Deliverable(s):** *(Due XXXX weeks from NTP)* 
 - Full Scale Example Model Run (All Zones, Skims, and Households) of All Implemented Sub-Models for the Two Additional Regions
 - Informal Comparisons of Model Results to Expected Results
 - Updated Source Code, Configuration Files, Documentation, and Tests

**Comments**
 - xxxx

[top](#table-of-contents)

### Task 6: Verification and Remaining Fixes
The goal of this task is to continue to verify, and correct as needed, all implemented sub-models.  Consultant will work through the sub-models by comparing high level results to existing MTC TM1 calibration/validation summaries and fixing any issues.  Consultant will also re-factor/organize the file/folder setup in order to improve the separation of concerns as budget permits and as the PMC desires.  Consultant will update the source code, documentation, and tests as a result of any revisions to the framework.

**Deliverable(s):** *(Due XXXX weeks from NTP)* 
 - Full Scale Example Model Run (All Zones, Skims, and Households) of All Implemented Sub-Models 
 - Informal Comparisons of Model Results to Expected Results
 - Updated Source Code, Configuration Files, Documentation, and Tests

**Comments**
 - xxxx

[top](#table-of-contents)
