### Overview
Phase IV in the second half of 2018 will focus on shadow pricing, parking models, multi-processing, and integration of multiple zone system support.

### Table of Contents
[Task 1: Project Management](#task-1-project-management)  
[Task 2: Verification](#task-2-verification)  
[Task 3: Completing Implementation](#task-3-completing-implementation)  
[Task 4: Multi-Processing](#task-4-multi-processing)  
[Task 5: Shadow Pricing](#task-5-shadow-pricing)  
[Task 7: Multiple Zones Systems](#task-7-multiple-zone-systems)  
[Task 8: Parking Models](#task-8-parking-models)  

### Task 1: Project Management
  The purpose of this first task is to manage the overall project, including invoicing and conference calls with the project team, and coordination with the AMPO agency partners.  All deliverables, including meeting notes, software, tests, documentation, and issue tracking will be managed through GitHub.  UrbanLabs will twice review project progress and QA/QC select project deliverables, as identified by the AMPO partners.
  
**Deliverable(s):** *(Due XXXX weeks from NTP)*
- Management of Bi-Weekly Meetings
- Pre- and Post-Meeting Notes
- Invoicing and Progress Reports
- Client Coordination
- QA/QC of Select Deliverables

**Comments**
 - xxxx

[top](#table-of-contents)

### Task 2: Verification
The goal of this task is to develop a shadow pricing module for the mandatory destination choice models.  Shadow pricing is an iterative mechanism that works to match estimated workers and students in each zone to input employment and enrollment totals.  The calculated shadow prices are part of the destination choice model utilities and also output to a file so they can seed subsequent model runs in order to reduce run time.  Shadow pricing in MTC travel model one is done by destination choice size variable segment (work low income, work medium income, work high income, work very high income, university, school grade, school high), zone, and walk transit sub-zone market (no walk %, short walk %, long walk %). 

The ActivitySim Shadow Pricing module will operate on the user defined set of destination choice size terms by zone and purpose only.  It will not include walk transit sub-zone markets since these are currently not in ActivitySim.  It will also not include income segmentation for now.  The procedure will be implemented before multi-threading/processing is added to ActivitySim since shadow pricing requires summing data across threads/processes (assuming threads/processes process batches of households for example).  Due to the iterative nature of the shadow pricing calculation, it will be implemented efficiently as possible. The module will include the ability to save results for input to subsequent model runs. We will revise the existing ActivitySim mandatory destination choice sub-models to use the new shadow pricing code.  The new procedures will be described in the online documentation.
   
**Deliverable(s):** *(Due XXXX weeks from NTP)*
- Shadow Pricing Calculation Procedure and Interface
- Updated Mandatory Destination Choice Sub-Models to Use Shadow Pricing Module
- Updated Documentation and Tests

**Comments**
 - ( JEF ) It always sort of bugged me that the shadow prices in CT-RAMP 1 were segmented by income and walk market. I am not sure why the code was designed this way but it seems like overkill, and could result in some very different prices for each segment, which isn't intuitively obvious. So I would suggest that you start simply, by calculating prices across zones. If there are convergence problems one can always add the segmentation later. ( Ben ) We'll just do prices by purpose and zone for now, as noted above.
 - ( Joe ) What does transit subzones not being implemented mean for overall model system implementation? ( Ben ) It means we won't be segmenting zone demand into three submarkets - percent with short walk to transit, long walk to transit, and no walk to transit.  This means the initial version of the example will probably not forecast transit travel as well at the zone level.  We've decided to not implement this since it makes the code a mess and the multiple zone system approach used by MTC TM2, SANDAG, PSRC, and others is a better approach.
 - ( Joe ) Due to the iterative nature of shadow price calculation, I think it would be good to ensure that process is implemented efficiently. ( Ben ) Yes, as noted above.  

[top](#table-of-contents)

### Task 3: Completing Implementation
The goal of this task is to continue to verify, and correct as needed, all implemented sub-models.  Consultant will work through the sub-models in order and fix as many unresolved issues, such as implementing missing utility variables, logsums information, time windows, additional time periods, etc., as budget allows.  Unresolved issues are noted in the [Progress Report](https://github.com/activitysim/activitysim/wiki/Progress-Report-Phase-3) or the [Issues](https://github.com/activitysim/activitysim/issues).  Consultant will also re-factor/organize the file/folder setup in order to improve the separation of concerns as budget permits and as the PMC desires.  Consultant will update the source code, documentation, and tests as a result of any revisions to the framework.

**Deliverable(s):** *(Due XXXX weeks from NTP)* 
 - Full Scale Example Model Run (All Zones, Skims, and Households) of All Implemented Sub-Models 
 - Informal Comparisons of Model Results to Expected Results
 - Updated Source Code, Configuration Files, Documentation, and Tests

**Comments**
 - ***

[top](#table-of-contents)

### Task 4: Multi-Processing
The goal of this task is to revise ActivitySim to make use of multiple machine threads in order to reduce model run times. Currently, all ActivitySim procedures run in a single thread. Within each sub-model, operations are chunked into reasonably sized chunks (for instance 5000 tours for choosing tour mode) in order to avoid creating data structures that are too big for the available memory. ActivitySim iterates through these chunks in a single thread and accumulates the results as needed.

Instead of iterating through the chunks, ActivitySim will concurrently operate on the chunks via multi-threading/processing. This means creating thread/process-safe shared data structures, dispatching chunks of choosers to different threads/processes, accumulating the results in a thread/process-safe manner, and waiting for all the threads/processes to complete before moving on. We will begin this task by researching promising relevant libraries such as Dask, a parallel computing library written on top of numpy and pandas and Python's built-in multiprocessing library. Threading within process is an unlikely solution given Python's Global Interpreter Lock (GIL). We will then prototype multi-threading/processing for one sub-model and share our findings with the AMPO partners. Upon selection of an approach, we will revise the example to use the new framework, and the updated software will be described in the online documentation.

**Deliverable(s):** *(Due XXXX weeks from NTP)*
  - Prototype Multi-Threaded/Process Sub-Model
  - Integration of Multi-Threading/Processing into ActivitySim
  - Updated Example
  - Updated Documentation and Tests

**Comments**
 - JEF: Multi-threading should have been built into the design of the framework from the start, but since it wasn't, this task will be the most challenging activity out of anything else in this scope of work. It will require investigation, implementation, testing, refactoring of data structures, and significant loss of hair. I suggest phasing this task first, as it could affect the data pipeline task, calculation of logsums, shadow prices, etc. - and devote of a significant portion of the overall budget to this.

[top](#table-of-contents)

### Task 5: Shadow Pricing
The goal of this task is to develop a shadow pricing module for the mandatory destination choice models.  Shadow pricing is an iterative mechanism that works to match estimated workers and students in each zone to input employment and enrollment totals.  The calculated shadow prices are part of the destination choice model utilities and also output to a file so they can seed subsequent model runs in order to reduce run time.  Shadow pricing in MTC travel model one is done by destination choice size variable segment (work low income, work medium income, work high income, work very high income, university, school grade, school high), zone, and walk transit sub-zone market (no walk %, short walk %, long walk %). 

The ActivitySim Shadow Pricing module will operate on the user defined set of destination choice size terms by zone and purpose only.  It will not include walk transit sub-zone markets since these are currently not in ActivitySim.  It will also not include income segmentation for now.  The procedure will be implemented before multi-threading/processing is added to ActivitySim since shadow pricing requires summing data across threads/processes (assuming threads/processes process batches of households for example).  Due to the iterative nature of the shadow pricing calculation, it will be implemented efficiently as possible. The module will include the ability to save results for input to subsequent model runs. We will revise the existing ActivitySim mandatory destination choice sub-models to use the new shadow pricing code.  The new procedures will be described in the online documentation.
   
**Deliverable(s):** *(Due XXXX weeks from NTP)*
- Shadow Pricing Calculation Procedure and Interface
- Updated Mandatory Destination Choice Sub-Models to Use Shadow Pricing Module
- Updated Documentation and Tests

**Comments**
 - ( JEF ) It always sort of bugged me that the shadow prices in CT-RAMP 1 were segmented by income and walk market. I am not sure why the code was designed this way but it seems like overkill, and could result in some very different prices for each segment, which isn't intuitively obvious. So I would suggest that you start simply, by calculating prices across zones. If there are convergence problems one can always add the segmentation later. ( Ben ) We'll just do prices by purpose and zone for now, as noted above.
 - ( Joe ) What does transit subzones not being implemented mean for overall model system implementation? ( Ben ) It means we won't be segmenting zone demand into three submarkets - percent with short walk to transit, long walk to transit, and no walk to transit.  This means the initial version of the example will probably not forecast transit travel as well at the zone level.  We've decided to not implement this since it makes the code a mess and the multiple zone system approach used by MTC TM2, SANDAG, PSRC, and others is a better approach.
 - ( Joe ) Due to the iterative nature of shadow price calculation, I think it would be good to ensure that process is implemented efficiently. ( Ben ) Yes, as noted above.  

[top](#table-of-contents)

### Task 6: Multiple Zone Systems
Integration of the [multiple zone system design](Multiple-Zone-Systems-Design).

**Deliverable(s):** *(Due XXXX weeks from NTP)*
  - Integration of Support for Multiple Zone Systems into ActivitySim
  - Updated Example
  - Updated Documentation and Tests

**Comments**
 - ***

[top](#table-of-contents)

### Task 7: Parking Models
MTC TM1 has two parking models: free parking eligibility at the person level and CBD parking location choice at the stop/trip level.  The free parking eligibility model uses household and person level information (including work location choice) to identify if the person has free parking at work.  The CBD parking location model is segmented by mandatory free, mandatory paid, and non-mandatory and is only run if the stop destination choice is the user specified CBD (as coded as a TAZ attribute).  The model requires a distance skim and parking cost by TAZ.  Unlike other parking location models, the TM1 CBD parking location model is not shadow priced (i.e. iterated based on capacity).  The new procedures will be described in the online documentation.

**Deliverable(s):** *(Due XXXX weeks from NTP)*
- Parking Models
- Updated Example, including Expression and Config Files
- Updated Documentation and Tests

**Comments**
 - ( Joe ) Are the parking models to be implemented? ( Ben ) Yes, they are now in the scope.

[top](#table-of-contents)