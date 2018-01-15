#[Task 4 Accessibilities](https://github.com/activitysim/activitysim/wiki/Phase-2-Scope-of-Work#task-4-accessibility-calculation-procedure)
  - accessibilities implemented, tested, and documented
  - includes tracing
  - still need to trace temporary variables
  - exhausted accessibilities budget so simplified destination choice logsums will need to be done later if budget permits (see below)

#[Task 7 Nested Logit](https://github.com/activitysim/activitysim/wiki/Phase-2-Scope-of-Work#task-7-nested-logit-choice-model-engine)
  - implemented for tour mode choice
  - initial implementation committed 
  - only implemented for simple simulate, not interaction simulate (such as destination choice)
  - see activitysim.py/nested_simulate() and example/configs/tour_mode_choice.yaml to get started
  - rename mnl.py to nl.py since does nesting as well?
  - Ben to review and update documentation
  - Need to note which already implemented models should be nested logit instead of MNL as well

#[Task 1 Project Admin](https://github.com/activitysim/activitysim/wiki/Phase-2-Scope-of-Work#task-1-project-management)
  - Bill issued verbal NTP for [Task 10](https://github.com/activitysim/activitysim/wiki/Phase-2-Scope-of-Work#task-10-additional-revisions-to-phase-1-implementation) on 08/11/16 so we'll get started on this
  - Task 10 starts with correctly removing NA alternatives and then re-running full model and tracing results for failed HHs
  - exhausted accessibilities budget so simplified destination choice logsums will need to be done under [Task 8](https://github.com/activitysim/activitysim/wiki/Phase-2-Scope-of-Work#task-8-inclusion-of-mode-choice-logsums-in-utility-functions) if budget permits
  - we have spent about $100k of the $185k project budget 
  - after Task 10, we'll start on [Task 8](https://github.com/activitysim/activitysim/wiki/Phase-2-Scope-of-Work#task-8-inclusion-of-mode-choice-logsums-in-utility-functions)