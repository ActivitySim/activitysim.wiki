#DRAFT 01/23/17

### Overview
Phase 3 of ActivitySim development is focused on improving the data pipelining procedures and implementing remaining sub-models in order to more easily add additional contributors to the effort.  Once the core features of the system are in place, the plan is for a couple of the AMPO partner staff to assist in implementing the first release in 2018.

### Table of Contents
[Task 1: Project Management](#task-1-project-management)  
[Task 2: Stop-Level Models](#task-2-stop-level-models)  
[Task 3: Joint Tour models](#task-3-joint-tour-models)   
[Task 4: Informed Sampling Procedure](#task-4-informed-sampling-procedure)  
[Task 5: Shadow Pricing](#task-5-shadow-pricing)  
[Task 6: Completing Phase 1 Models](#task-6-completing-phase-1-models)  

### Task 1: Project Management
  The purpose of this first task is to manage the overall project, including invoicing and conference calls with the project team, and coordination with the AMPO agency partners.  All deliverables, including meeting notes, software, tests, documentation, and issue tracking will be managed through GitHub.  UrbanLabs will twice review project progress and QA/QC select project deliverables, as identified by the AMPO partners.
  
**Deliverable(s):** *(Due XXXX weeks from NTP)*
- Management of Bi-Weekly Meetings
- Pre- and Post-Meeting Notes
- Invoicing and Progress Reports
- Client Coordination
- QA/QC of Select Deliverables

**Comments**
 - ( Elizabeth ) **User Definition / Restructure existing processes:** Just reiterating my vote that this be a explicit task, possibly named "Design for User Effectiveness" or similar which would have subtasks to define user types and their needs and then restructure existing code to more effectively serve each of these users.  
 - ( Elizabeth ) **Agile Project Management Practices:**  As velocity on this project increases and potentially more developers become involved, I suggest that we start using true agile project management practices with users, user-stories, etc.  
 - ( Elizabeth ) **Management Plan and User Community Maintenance:** At TRB we had discussed specific deliverables and budget associated with developing a management plan for the future and managing any pull requests/coordination/publicity with other users.  
 - ( Elizabeth ) **Add Additional Contributors:** I agree that doubling Jeff's time makes sense as it wasn't too significant to begin with.  However, one way to test usability/maintainability/extensibility is to have multiple contributors.  @lmz suggested she would be interested in peeling off a task or two and I'm guessing other agency staff and potentially other consulting resources may be good to get involved.

[top](#table-of-contents)

###Task 2: Stop-Level Models
The goal of this task is to implement the stop frequency, purpose, scheduling, destination sampling, and destination sub-models and to finish implementing stop mode choice.  The stop frequency model is similar to the tour frequency model but also requires information about the traveler's skeleton schedule (such as number of tours scheduled) and tour attributes such as purpose and start time.  The MTC travel model one stop purpose model simply samples from a probability distribution given tour purpose, direction, departure time, and person type.  The MTC travel model one stop scheduling model also samples from a probability distribution given tour purpose, direction, departure time, and trip number.

The next step in this task is to complete the partially implemented trip mode choice sub-model by adding walk and bike alternatives, support for all purposes, using the correct OD pairs and time periods, using actual trips instead of tours, etc.  This sub-model needs to be in place before stop destination choice because destination choice is predicated on availability of trip modes for the tour and uses logsums from trip mode choice as an explanatory variable.  General support for logsums will be completed under the earlier Logsums task, and so the focus here is on integration of logsums into the stop models.

The stop destination sampling model is similar to the tour destination sampling model but sequentially processes the stops from tour origin to destination when outbound and then destination to origin when inbound.  When doing so, the model calculates out-of-direction network costs in two-parts: origin to alternative stop + alternative stop to next destination.  We expect to vectorize these sequential models by segmenting the model by number of stops on the tour leg in order to apply the same calculation to record.  This is essentially the same vectorization plan as was done for the CDAP re-write.  The new procedures will be described in the online documentation.

**Deliverable(s):** *(Due XXXX weeks from NTP)*
- Stop-level Models
- Updated Example, including Expression and Config Files
- Updated Documentation and Tests

**Comments**
 - JEF: There are problems with the current CT-RAMP implementation in stop frequency\purpose that result in simulation errors (dead-ends) under certain circumstances that we need to fix in these models. 

[top](#table-of-contents)

###Task 3: Joint Tour Models
The goal of this task is to implement the joint tour frequency, party composition, person participation, scheduling, and destination sub-models. The joint tour frequency and party composition models are relatively straightforward and should be easily vectorized.  The joint tour person participation model currently loops through household persons until a valid tour party is formed.  Within the loop, a switch statement based on the party composition sets up and solves the relevant expression file for a) adults only, b) children only, or c) mixed, adults and children.  After solving the relevant model, it checks for a valid party and if not, then it repeats the participation choice with new random numbers.  

Vectorizing the joint tour person participation model will require re-structuring the problem into a series of pandas tables with rows and columns being persons and joint tours or vice versa.  The goal is to switch from a for loop within each tour to a for loop that operates on all relevant tours at once.  It will also require the calculation of available person time windows, which is required for the partially implemented duration models as well.  These calculations will likely be added to the household and person tables as methods to calculate person time availability.  The method will accept a vector of households or persons and return a vector of time window availability by operating on a vectorized representation of person time use throughout the day.

The joint tour scheduling model is similar to the existing other partially implemented scheduling models.  It will be implemented under this task and depends on some of the key missing features noted earlier - calculation of time windows and logsums. These missing expressions and underlying software will be as faithfully implemented as possible within the available budget (in in addition to what is done in other tasks).  

The joint tour destination models are similar to the other partially implemented destination models.  The new procedures will be described in the online documentation.

**Deliverable(s):** *(Due XXXX weeks from NTP)*
- Joint Tour Models
- Updated Example, including Expression and Config Files
- Updated Documentation and Tests

**Comments**
 - xxxx

[top](#table-of-contents)

###Task 4: Fix Random Number Sequences 
The goal of this task is to add the ability to fix random number sequences during the model run in order to replicate results under various setups.  Some example setups include: a) restarting the model run in the middle of the run and getting the same results as before, b) running the same household under different sampling plans and getting the same results (assuming there is no interaction between households, i.e. shadow pricing), and c) helping to ensure stable results across alternative network scenarios so that differences in results are due primarily to changes in inputs and not random number sequencing.  MTC travel model one has a separate random number generator object for each household and then generates random numbers in sequence from the start of the run.  The model also has some additional functionality to keep track of numbers drawn before and after each sub-model in order to be restarted, but the functions were often not called when required.  

For ActivitySim, we may implement an improved version with one random number generator object and each household by person by sub-model having different random seed offsets.  The random number offsets could be pandas attributes and be stored in the local data store so they will be available for downstream sub-models.  Requesting at once a vector of random numbers given a vector of offsets for each household, person, tour, etc. is a requirement.  The random number sequencing procedures and attributes will be described in the online documentation.  
  
**Deliverable(s):** *(Due XXXX weeks from NTP)* 
- Improved Random Number Management
- Updated Sub-Models
- Updated Documentation and Tests

**Comments**
 - ***

[top](#table-of-contents)

###Task 5: Informed Sampling Procedure 
The goal of this task is to revise the location choice sampling procedures so they intelligently sample destinations instead of simply randomly selecting a sample.  The procedure will specify the sampling expressions in pandas expression files, similar to other sub-models, and write the results into the local data store for use in downstream models.  Transit subzones will not be implemented.  The new procedures will be described in the online documentation.
  
**Deliverable(s):** *(Due XXXX weeks from NTP)*
- Destination Choice Sampling Procedures
- Updated Example
- Updated Documentation and Tests

**Comments**
 - JEF: Is the intelligent destination choice sampling procedure really needed at this stage? I am asking because it isn’t strictly necessary to get the model software fully implemented and producing results, and doesn’t affect the rest of the code in the way that, for example, logsums and random number sequences do.

[top](#table-of-contents)

###Task 6: Shadow Pricing
The goal of this task is to develop a shadow pricing module for the mandatory destination choice models.  Shadow pricing is an iterative mechanism that works to match estimated workers and students in each zone to input employment and enrollment totals.  The calculated shadow prices are part of the destination choice model utilities and also output to a file so they can seed subsequent model runs in order to reduce run time.  Shadow pricing in MTC travel model one is done by destination choice size variable segment (work low income, work medium income, work high income, work very high income, university, school grade, school high), zone, and walk transit sub-zone market (no walk %, short walk %, long walk %). 

The ActivitySim Shadow Pricing module will operate on the user defined set of destination choice size terms segments by zone.  It will not include walk transit sub-zone markets since these are currently not in ActivitySim.  The procedure will be implemented before multi-threading/processing is added to ActivitySim since shadow pricing requires summing data across threads/processes (assuming threads/processes process batches of households for example).  The module will include the ability to save results for input to subsequent model runs. We will revise the existing ActivitySim mandatory destination choice sub-models to use the new shadow pricing code.  The new procedures will be described in the online documentation.
   
**Deliverable(s):** *(Due XXXX weeks from NTP)*
- Shadow Pricing Calculation Procedure and Interface
- Updated Mandatory Destination Choice Sub-Models to Use Shadow Pricing Module
- Updated Documentation and Tests

**Comments**
 - JEF: It always sort of bugged me that the shadow prices in CT-RAMP 1 were segmented by income and walk market. I am not sure why the code was designed this way but it seems like overkill, and could result in some very different prices for each segment, which isn't intuitively obvious. So I would suggest that you start simply, by calculating prices across zones. If there are convergence problems one can always add the segmentation later.
 - JEF: Is the shadow pricing procedure really needed at this stage? I am asking because it isn’t strictly necessary to get the model software fully implemented and producing results, and doesn’t affect the rest of the code in the way that, for example, logsums and random number sequences do.

[top](#table-of-contents)  

###Task 7: Completing Phase 1 Models 
The goal of this task is to continue to verify, and correct as needed, sub-models implemented in phase 1.  Consultant will work through the sub-models in order and fix as many unresolved issues, such as implementing missing utility variables, logsums information, time windows, additional time periods, etc., as budget allows.  Consultant may also re-factor/organize the file/folder setup in order to improve the separation of concerns.  Consultant will update the source code, documentation, and tests as a result of any revisions to the framework.

**Deliverable(s):** *(Due XXXX weeks from NTP)* 
 - Full Model Run with All Zones, Skims, and Households of the Sub-Models Implemented
 - Comparisons of Model Results to Expected Results
 - Updated Source Code, Configuration Files, Documentation, and Tests

**Comments**
 - (Daniels, Clint) Does this get us a fully functional replica of Travel Model One?

[top](#table-of-contents)  