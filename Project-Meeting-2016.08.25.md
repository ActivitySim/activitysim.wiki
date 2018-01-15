#[Task 4 Accessibilities](https://github.com/activitysim/activitysim/wiki/Phase-2-Scope-of-Work#task-4-accessibility-calculation-procedure)
  - completed tracing of temporary variables

#[Task 7 Nested Logit](https://github.com/activitysim/activitysim/wiki/Phase-2-Scope-of-Work#task-7-nested-logit-choice-model-engine)
  - completed nested logit model, including tracing and tests
  - renamed mnl.py to nl.py
  - completed review and updated documentation
  - No other already implemented models need to be switched from MNL to NL
  - Added [Issue #110](https://github.com/activitysim/activitysim/issues/110) for tracking comments related to NL 
  - will add toggle to all models so they can be easily switched from MNL to NL for example
    - will require each model has a yaml file for example
    - will test with a NL auto ownership model like for SANDAG
    - will add to documentation once implemented

#[Task 10 Full Model Run](https://github.com/activitysim/activitysim/wiki/Phase-2-Scope-of-Work#task-10-additional-revisions-to-phase-1-implementation)
  - Still waiting on paper NTP from Bill for Task 10
  - Kicked off full model run with latest code but model crashed in CDAP model
  - Will investigate once Jeff returns from Europe this weekend
  - Will also start on correctly removing NA alternatives - see [Issue #93](https://github.com/activitysim/activitysim/issues/93)
  - tracing broken households may not work since random number sequencing is unstable

#[Task 1 Project Management](https://github.com/activitysim/activitysim/wiki/Phase-2-Scope-of-Work#task-1-project-management)
  - We will soon ask Elizabeth (@e-lo) to review what we have delivered.  We will do this after we get a full model run completed
  - OSG's review will come later once we get into distribution and threading
  - MOA for future year funding signed by SANDAG and currently being reviewed by MTC and PSRC