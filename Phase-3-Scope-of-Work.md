#DRAFT

### Table of Contents
[Task 1: Project Management](#task-1-project-management)  
[Task 2: Logsums in Utility Functions](#task-2-logsums-in-utility-functions)  
[Task 3: Shadow Pricing](#task-3-shadow-pricing)   
[Task 4: Threading](#task-4-threading)   
[Task 5: Data Pipelining](#task-5-data-pipelining)   
[Task 6: Finishing Up of Phase 1 Models](#task-6-finishing-up-of-phase-1-models)  

****

### Task 1: Project Management
  The purpose of this first task is to manage the overall project, including invoicing and conference calls with the project team, and coordination with the AMPO agency partners.  All deliverables, including meeting notes, software, tests, documentation, and issue tracking will be managed through GitHub.  UrbanLabs will twice review project progress and QA/QC select project deliverables, as identified by the AMPO partners.
  
**Deliverable(s):** *(Due 52 weeks from NTP)*
- Participation in Bi-Weekly Meetings
- Pre- and Post-Meeting Notes
- Invoicing and Progress Reports
- Client Coordination
- QA/QC of Select Deliverables

[top](#table-of-contents)

### Task 2: Logsums in Utility Functions
The goal of this task is to develop the functionality to calculate discrete choice model logsums and to then make them accessible to upstream model calculations.  The most common application of this is calculating mode choice model logsums (i.e. multimodal accessibility) for each potential destination in a destination choice model.  Since ActivitySim is solving each sub-model for all choosers at once, it also needs to solve logsums for all tours/trips/etc. at once, and then store the results in-memory and/or the data store for later use in pandas expressions in other sub-models.  

We will begin this task by implementing the MTC travel model one tour mode choice model and logsum calculation engine.  We will likely simplify the mode choice model by including only a handful of utility expressions in order to focus on the functionality and its correctness, rather than on the actual model design.  The simplified implementation will include at least one variable from each type of data object in order to ensure all the required data connections/interfaces are implemented.  We will revise the existing ActivitySim sub-models to use the new logsums interface.  The new procedures will be described in the online documentation.
  
**Deliverable(s):** *(Due 8 weeks from NTP)*
- Simplified Mode Choice Logsums Calculation Procedure and Interface
- Updated Sub-Models to Use Logsums Interface
- Updated Documentation and Tests

[top](#table-of-contents)  

###Task 3: Shadow Pricing
The goal of this task is to develop a shadow pricing module for the mandatory destination choice models.  Shadow pricing is an iterative mechanism that works to match estimated workers and students in each zone to input employment and enrollment totals.  The calculated shadow prices are part of the destination choice model utilities and also output to a file so they can seed subsequent model runs in order to reduce run time.  Shadow pricing in MTC travel model one is done by destination choice size variable segment (work low income, work medium income, work high income, work very high income, university, school grade, school high), zone, and walk transit sub-zone market (no walk %, short walk %, long walk %). 

The ActivitySim Shadow Pricing module will operate on the user defined set of destination choice size terms segments by zone.  It will not include walk transit sub-zone markets since these are currently not in ActivitySim.  The procedure will be implemented before threading is added to ActivitySim since shadow pricing requires summing data across threads (assuming different threads process different batches of households).  The module will include the ability to save results for input to subsequent model runs. We will revise the existing ActivitySim mandatory destination choice sub-models to use the new shadow pricing code.  The new procedures will be described in the online documentation.
   
**Deliverable(s):** *(Due 16 weeks from NTP)*
- Shadow Pricing Calculation Procedure and Interface
- Updated Mandatory Destination Choice Sub-Models to Use Shadow Pricing Module
- Updated Documentation and Tests

[top](#table-of-contents)  

***
###Task 4: Threading
The goal of this task is to.  
  
**Deliverable(s):** *(Due 28 weeks from NTP)*
- Intelligent Use of Threading throughout ActivitySim
- Updated Specifications and Documentation
- Tests and Test Results  

[top](#table-of-contents)  

***
###Task 5: Data Pipelining
The goal of this task is to better manage the movement and transformation of data within ActivitySim through the development of a consistent, comprehensive, and efficient approach to data pipelining.  Currently, ActivitySim uses [orca](https://pypi.python.org/pypi/orca) to define sub-model inputs and to setup and run the sub-models.  The outputs of sub-models, which are often the inputs to later sub-models, are not explicitly defined and are simply stored in-memory and available if needed.  Nothing, including fundamental outputs such as trip matrices, is currently written to disk.

The purpose of this task to develop software to make the user interface for data inputs and outputs easier and to improve the orchestration of model setup and running.  This will include the development of ActivitySim specific functions/classes/etc. for reading and writing data, getting and setting inputs and outputs of model steps, starting and stopping model runs for debugging, and regression testing of sub-models.  Orca and/or possibly other data pipelining libraries such as [Luigi](https://github.com/spotify/luigi) will be used.  The example will be revised to use the new data pipelining framework and the new procedures will be described in the online documentation.
  
**Deliverable(s):** *(Due 36 weeks from NTP)*
- Data Pipelining Procedures
- Updated Example
- Updated Documentation and Tests

[top](#table-of-contents)  

***

###Task 6: Finishing Up of Phase 1 Models 
The goal of this task is to continue to successfully run and verify all phase 1 implemented sub-models for the full set of zones, skims, and households in order to eliminate any significant issues in the phase 1 components.  Consultant will use the new trace feature to help identify issues.  Consultant will update any source code, documentation and tests as a result of any findings and revisions to the framework.  Consultant cost on a time and materials basis cannot exceed the task budget without authorization from the AMPO partners.

**Deliverable(s):** *(Due 44 weeks from NTP)* 
 - Successful Full Model Run with All Zones, Skims, and Households of the Sub-Models Implemented in Phase 1
 - Comparisons of Model Results to Expected Results
 - Updated Source Code, Configuration Files, Documentation, and Tests

[top](#table-of-contents)  