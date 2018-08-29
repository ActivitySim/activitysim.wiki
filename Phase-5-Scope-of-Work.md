### Overview
Phase V will be performed during FY1920, ending in June 2020, and is likely to focus on integration of three zone system support (TAZ, MAZ/parcels, transit stops), transit virtual path building, parking models, support for initial implementation in two regions, and verification of model results and remaining fixes.

### Table of Contents
[Task 1: Project Management](#task-1-project-management)  
[Task 2: Three Zone Systems](#task-2-three-zone-systems)  
[Task 3: Transit Virtual Path Building](#task-3-transit-virtual-path-building)  
[Task 4: Parking Models](#task-4-parking-models)  
[Task 5: Implementation Support for Two Regions](#task-5-implementation-support-for-two-regions)  
[Task 6: Verification and Remaining Fixes](#task-6-verification-and-remaining-fixes)  

### Task 1: Project Management
  The purpose of this first task is to manage the overall project, including invoicing and conference calls with the project team, and coordination with the AMPO agency partners.  All deliverables, including meeting notes, software, tests, documentation, and issue tracking will be managed through GitHub.  UrbanLabs will twice review project progress and QA/QC select project deliverables, as identified by the AMPO partners.
  
**Deliverable(s):** *(Due XXX weeks from NTP)*
- Management of Bi-Weekly Meetings
- Pre- and Post-Meeting Notes
- Invoicing and Progress Reports
- Client Coordination
- QA/QC of Select Deliverables

**Comments**
 - xxxx

[top](#table-of-contents)

### Task 2: Three Zone Systems

**Deliverable(s):** *(Due XXX weeks from NTP)*
- xxxx

**Comments**
 - xxxx

[top](#table-of-contents)

### Task 3: Transit Virtual Path Building

**Deliverable(s):** *(Due XXX weeks from NTP)*
- xxxx

**Comments**
 - xxxx

[top](#table-of-contents)

### Task 4: Parking Models
MTC TM1 has two parking models: free parking eligibility at the person level and CBD parking location choice at the stop/trip level. The free parking eligibility model uses household and person level information (including work location choice) to identify if the person has free parking at work. The CBD parking location model is segmented by mandatory free, mandatory paid, and non-mandatory and is only run if the stop destination choice is the user specified CBD (as coded as a TAZ attribute). The model requires a distance skim and parking cost by TAZ. Unlike other parking location models, the TM1 CBD parking location model is not shadow priced (i.e. iterated based on capacity). The new procedures will be described in the online documentation.

**Deliverable(s):** (Due XXX weeks from NTP)
  - Parking Models
  - Updated Example, including Expression and Config Files
  - Updated Documentation and Tests

**Comments**
 - xxxx

[top](#table-of-contents)

### Task 5: Implementation Support for Two Regions
The goal of this task is to setup two additional regions as test examples in order to begin the transition from the existing models to ActivitySim-based models.  Consultant will assist the agency partners in preparing all the input data and revising sub-model expression files as required.  The level of implementation at this point assumes the new regional models will use the existing TM1 implemented sub-models, but key structural components such as modes and times-of-day will be localized.  Consultant will also re-factor the code in order to improve the flexibility for implementation in new regions as budget permits and as the PMC desires.  Consultant will update the source code, documentation, and tests as a result of any revisions to the framework.

**Deliverable(s):** *(Due XXX weeks from NTP)* 
 - Full Scale Example Model Run of All Implemented Sub-Models for the Two Additional Regions
 - Informal Comparisons of Model Results to Expected Results
 - Updated Source Code, Configuration Files, Documentation, and Tests

**Comments**
 - xxxx

[top](#table-of-contents)

### Task 6: Verification and Remaining Fixes
The goal of this task is to continue to verify, and correct as needed, all implemented sub-models.  Consultant will work through the sub-models by comparing high level results to existing MTC TM1 calibration/validation summaries and fixing any issues.  Consultant will also re-factor/organize the file/folder setup in order to improve the separation of concerns as budget permits and as the PMC desires.  Consultant will update the source code, documentation, and tests as a result of any revisions to the framework.

**Deliverable(s):** *(Due XXX weeks from NTP)* 
 - Full Scale Example Model Run (All Zones, Skims, and Households) of All Implemented Sub-Models 
 - Informal Comparisons of Model Results to Expected Results
 - Updated Source Code, Configuration Files, Documentation, and Tests

**Comments**
 - xxxx

[top](#table-of-contents)
