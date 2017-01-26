#DRAFT 01/23/17

### Overview
Phase 3 of ActivitySim development is focused on improving the data pipelining procedures and implementing remaining sub-models in order to more easily add additional contributors to the effort.  Once the core features of the system are in place, with the exception of multi-processing, the plan is for a couple of the AMPO partner staff to assist in implementing the first release in 2018.

### Table of Contents
[Task 1: Project Management](#task-1-project-management)  
[Task 2: Multi-Threading/Processing](#task-2-Multi-Threading/Processing)  
[Task 3: Multiple Zones Systems](#task-3-multiple-zone-systems)  
[Task 4: Completing Implementation](#task-4-completing-implementation)  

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

### Task 2: Multi-Threading/Processing
The goal of this task is to revise ActivitySim to make use of multiple machine threads in order to reduce model run times. Currently, all ActivitySim procedures run in a single thread. Within each sub-model, operations are chunked into reasonably sized chunks (for instance 5000 tours for choosing tour mode) in order to avoid creating data structures that are too big for the available memory. ActivitySim iterates through these chunks in a single thread and accumulates the results as needed.

Instead of iterating through the chunks, ActivitySim will concurrently operate on the chunks via multi-threading/processing. This means creating thread/process-safe shared data structures, dispatching chunks of choosers to different threads/processes, accumulating the results in a thread/process-safe manner, and waiting for all the threads/processes to complete before moving on. We will begin this task by researching promising relevant libraries such as Dask, a parallel computing library written on top of numpy and pandas and Python's built-in multiprocessing library. Threading within process is an unlikely solution given Python's Global Interpreter Lock (GIL). We will then prototype multi-threading/processing for one sub-model and share our findings with the AMPO partners. Upon selection of an approach, we will revise the example to use the new framework, and the updated software will be described in the online documentation.

**Deliverable(s):** *(Due 12 weeks from NTP)*
  - Prototype Multi-Threaded/Process Sub-Model
  - Integration of Multi-Threading/Processing into ActivitySim
  - Updated Example
  - Updated Documentation and Tests

**Comments**
 - JEF: Multi-threading should have been built into the design of the framework from the start, but since it wasn't, this task will be the most challenging activity out of anything else in this scope of work. It will require investigation, implementation, testing, refactoring of data structures, and significant loss of hair. I suggest phasing this task first, as it could affect the data pipeline task, calculation of logsums, shadow prices, etc. - and devote of a significant portion of the overall budget to this.

[top](#table-of-contents)

### Task 3: Multiple Zones Systems
Integration of the multiple zone system design.

**Deliverable(s):** *(Due 24 weeks from NTP)*
  - Integration of Support for Multiple Zone Systems into ActivitySim
  - Updated Example
  - Updated Documentation and Tests

**Comments**
 - ***

[top](#table-of-contents)

### Task 4: Completing Implementation
Complete remaining todos.

**Deliverable(s):** *(Due 52 weeks from NTP)*
  - Updated software and tests
  - Updated example
  - Updated documentation

**Comments**
 - ***

[top](#table-of-contents)
