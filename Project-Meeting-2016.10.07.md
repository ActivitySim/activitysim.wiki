#[Task 1 Project Management](https://github.com/UDST/activitysim/wiki/Phase-2-Scope-of-Work#task-1-project-management)
  - [Task 10 Full Model Run](https://github.com/UDST/activitysim/wiki/Phase-2-Scope-of-Work#task-10-additional-revisions-to-phase-1-implementation) amendment is signed and executed
  - We've spent 75 percent of the project budget to date
    - Which is 85 percent of RSG's budget, which means we'll likely stop work in November as a result
    - How is the contract extension coming along? 
  - For remaining work, I suggest we continue to fix the current implementation ([Task 10 Full Model Run](https://github.com/UDST/activitysim/wiki/Phase-2-Scope-of-Work#task-10-additional-revisions-to-phase-1-implementation) ) as opposed to starting on [Task 8](https://github.com/UDST/activitysim/wiki/Phase-2-Scope-of-Work#task-8-inclusion-of-mode-choice-logsums-in-utility-functions) mode choice logsums

#[Task 10 Full Model Run](https://github.com/UDST/activitysim/wiki/Phase-2-Scope-of-Work#task-10-additional-revisions-to-phase-1-implementation)
  - CDAP has been completely re-implemented in a vectorized fashion as described in [#116](https://github.com/UDST/activitysim/issues/116)
  - Tests and source code documentation updated as well
  - 370k HHs running in 5 minutes with chunking, but no threading
  - Next steps
    - Update the website documentation 
    - Run it on the full example
    - Should we compare the results to existing MTC TM1 Java implementation?