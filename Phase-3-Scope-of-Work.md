### Table of Contents
[Task 1: Project Management](#task-1-project-management)  
[Task 2: Mode Choice Logsums in Utility Functions](#task-2-mode-choice-logsums-in-utility-functions)  
[Task 3: Shadow Pricing](#task-3-shadow-pricing)   
[Task 4: Threading](#task-4-threading)   
[Task 5: Data Pipelining](#task-5-data-pipelining)   
[Task 6: Finishing Up of Phase 1 Models](#task-6-finishing-up-of-phase-1-models)  

****

### Task 1: Project Management
  The purpose of this first task is to manage the overall project, including invoicing and conference calls with the project team, and coordination with the AMPO agency partners.  All deliverables, including meeting notes, software, tests, documentation, and issue tracking will be managed through GitHub.  Also included under this task is participation by UrbanLabs in project review/planning and QA/QC of select project deliverables.  
  
**Deliverable(s):** *(Due 50 weeks from NTP)*
- Participation in Bi-Weekly Meetings
- Pre-Meeting Progress Reports
- Meeting Notes
- Invoicing and Progress Reports
- Client Coordination
- QA/QC  

[top](#table-of-contents)  

###Task 2: Mode Choice Logsums in Utility Functions
The goal of this task is to develop the functionality to calculate discrete choice model logsums and to then make them accessible to upstream model calculations.  The most common application of this is calculating mode choice model logsums (i.e. multimodal accessibility) for each potential destination in a destination choice model.  Since ActivitySim is solving each sub-model for all choosers at once, it also needs to solve logsums for all tours/trips/etc. at once, and then store the results in the data store for later use as pandas expressions.  We will begin this task by implementing the MTC travel model one tour mode choice model and logsum calculation engine.  We will likely simplify the mode choice model by including only a handful of utility expressions in order to focus on the functionality and its correctness, rather than on the actual model design.  The simplified implementation will include at least one variable from each type of data object in order to ensure all the required data connections/interfaces are implemented.  To test usage of the logsums, we will revise the existing ActivitySim tour destination choice model.  The new procedures will be described in the online documentation as well.  
  
**Deliverable(s):** *(Due 44 weeks from NTP)*
- Simplified Mode Choice Logsums Calculation Procedure and Interface
- Updated Specifications and Documentation
- Tests and Test Results  

[top](#table-of-contents)  

###Task 3: Shadow Pricing
The goal of this task is to develop the functionality to calculate discrete choice model logsums and to then make them accessible to upstream model calculations.  The most common application of this is calculating mode choice model logsums (i.e. multimodal accessibility) for each potential destination in a destination choice model.  Since ActivitySim is solving each sub-model for all choosers at once, it also needs to solve logsums for all tours/trips/etc. at once, and then store the results in the data store for later use as pandas expressions.  We will begin this task by implementing the MTC travel model one tour mode choice model and logsum calculation engine.  We will likely simplify the mode choice model by including only a handful of utility expressions in order to focus on the functionality and its correctness, rather than on the actual model design.  The simplified implementation will include at least one variable from each type of data object in order to ensure all the required data connections/interfaces are implemented.  To test usage of the logsums, we will revise the existing ActivitySim tour destination choice model.  The new procedures will be described in the online documentation as well.  
  
**Deliverable(s):** *(Due 44 weeks from NTP)*
- Simplified Mode Choice Logsums Calculation Procedure and Interface
- Updated Specifications and Documentation
- Tests and Test Results  

[top](#table-of-contents)  

***
###Task 4: Threading
The goal of this task is to develop the functionality to calculate discrete choice model logsums and to then make them accessible to upstream model calculations.  The most common application of this is calculating mode choice model logsums (i.e. multimodal accessibility) for each potential destination in a destination choice model.  Since ActivitySim is solving each sub-model for all choosers at once, it also needs to solve logsums for all tours/trips/etc. at once, and then store the results in the data store for later use as pandas expressions.  We will begin this task by implementing the MTC travel model one tour mode choice model and logsum calculation engine.  We will likely simplify the mode choice model by including only a handful of utility expressions in order to focus on the functionality and its correctness, rather than on the actual model design.  The simplified implementation will include at least one variable from each type of data object in order to ensure all the required data connections/interfaces are implemented.  To test usage of the logsums, we will revise the existing ActivitySim tour destination choice model.  The new procedures will be described in the online documentation as well.  
  
**Deliverable(s):** *(Due 44 weeks from NTP)*
- Simplified Mode Choice Logsums Calculation Procedure and Interface
- Updated Specifications and Documentation
- Tests and Test Results  

[top](#table-of-contents)  

***
###Task 5: Data Pipelining
The goal of this task is to develop the functionality to calculate discrete choice model logsums and to then make them accessible to upstream model calculations.  The most common application of this is calculating mode choice model logsums (i.e. multimodal accessibility) for each potential destination in a destination choice model.  Since ActivitySim is solving each sub-model for all choosers at once, it also needs to solve logsums for all tours/trips/etc. at once, and then store the results in the data store for later use as pandas expressions.  We will begin this task by implementing the MTC travel model one tour mode choice model and logsum calculation engine.  We will likely simplify the mode choice model by including only a handful of utility expressions in order to focus on the functionality and its correctness, rather than on the actual model design.  The simplified implementation will include at least one variable from each type of data object in order to ensure all the required data connections/interfaces are implemented.  To test usage of the logsums, we will revise the existing ActivitySim tour destination choice model.  The new procedures will be described in the online documentation as well.  
  
**Deliverable(s):** *(Due 44 weeks from NTP)*
- Simplified Mode Choice Logsums Calculation Procedure and Interface
- Updated Specifications and Documentation
- Tests and Test Results  

[top](#table-of-contents)  

***

###Task 6: Finishing Up of Phase 1 Models 
The goal of this task is to successfully run all phase 1 implemented sub-models for the full set of zones, skims, and households in order to eliminate any significant issues in the phase 1 components.  An example significant issue to resolve is the proper handling of unavailable alternatives.  In order to get the full model run completed, Consultant will revise the code and configuration/expression files as needed.  Consultant will use the new trace feature to help identify issues.  Consultant will update any documentation and tests as a result of any revisions to the framework.  Consultant cost on a time and materials basis cannot exceed the task budget without authorization from AMPO.

**Deliverable(s):** *(Due 30 weeks from NTP)* 
 - Successful Full Model Run with All Zones, Skims, and Households of the Sub-Models Implemented in Phase 1
 - Updated Source Code, Configuration Files, Documentation, and Tests

[top](#table-of-contents)  