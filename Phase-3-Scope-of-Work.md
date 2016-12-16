### Table of Contents
[Task 1: Project Management](#task-1-project-management)  
[Task 2: Inclusion of Mode Choice Logsums in Utility Functions](#task-2-inclusion-of-mode-choice-logsums-in-utility-functions)  
[Task 10: Additional Revisions to Phase 1 Implementation](#task-10-additional-revisions-to-phase-1-implementation)

****

### Task 1: Project Management
  The purpose of this first task is to manage the overall project, including invoicing and conference calls with the project team, and coordination with the AMPO agency partners.  All deliverables, including meeting notes, software, tests, documentation, and issue tracking will be managed through GitHub.  Included in this task is two one-day in-person meetings for @bstabler and @toliwaga.  The first is for a project kickoff and architecture review/planning meeting, and the second is for a project update and planning meeting later in the year.  
  
Included in task 1 is Open Solutions Group’s participation in two one-day in-person implementation design/review meetings, as well as two half-day implementation design check-ins over the phone.  One of the implementation design/review meetings will include a presentation by Open Solutions Group on their experience with scientific computing applications and potential ideas for a distributed cloud-based ActivitySim implementation.  Also included under this task is participation by UrbanLabs in two one-day project kickoff and architecture review/planning meetings by phone.  Project team meeting are assumed to be in San Diego.  
  
UrbanLabs and Open Solutions Group will also provide QA/QC of select project deliverables, as requested by RSG and the agency partners, under this task.  
  
**Deliverable(s):** *(Due 50 weeks from NTP)*
- Participation in Bi-Weekly Meetings
- Pre-Meeting Progress Reports
- Meeting Notes
- Invoicing and Progress Reports
- Client Coordination
- QA/QC  

[top](#table-of-contents)  

###Task 8: Inclusion of Mode Choice Logsums in Utility Functions
The goal of this task is to develop the functionality to calculate discrete choice model logsums and to then make them accessible to upstream model calculations.  The most common application of this is calculating mode choice model logsums (i.e. multimodal accessibility) for each potential destination in a destination choice model.  Since ActivitySim is solving each sub-model for all choosers at once, it also needs to solve logsums for all tours/trips/etc. at once, and then store the results in the data store for later use as pandas expressions.  We will begin this task by implementing the MTC travel model one tour mode choice model and logsum calculation engine.  We will likely simplify the mode choice model by including only a handful of utility expressions in order to focus on the functionality and its correctness, rather than on the actual model design.  The simplified implementation will include at least one variable from each type of data object in order to ensure all the required data connections/interfaces are implemented.  To test usage of the logsums, we will revise the existing ActivitySim tour destination choice model.  The new procedures will be described in the online documentation as well.  
  
**Deliverable(s):** *(Due 44 weeks from NTP)*
- Simplified Mode Choice Logsums Calculation Procedure and Interface
- Updated Specifications and Documentation
- Tests and Test Results  

[top](#table-of-contents)  

***

###Task 10: Additional Revisions to Phase 1 Implementation 
The goal of this task is to successfully run all phase 1 implemented sub-models for the full set of zones, skims, and households in order to eliminate any significant issues in the phase 1 components.  An example significant issue to resolve is the proper handling of unavailable alternatives.  In order to get the full model run completed, Consultant will revise the code and configuration/expression files as needed.  Consultant will use the new trace feature to help identify issues.  Consultant will update any documentation and tests as a result of any revisions to the framework.  Consultant cost on a time and materials basis cannot exceed the task budget without authorization from AMPO.

**Deliverable(s):** *(Due 30 weeks from NTP)* 
 - Successful Full Model Run with All Zones, Skims, and Households of the Sub-Models Implemented in Phase 1
 - Updated Source Code, Configuration Files, Documentation, and Tests

[top](#table-of-contents)  