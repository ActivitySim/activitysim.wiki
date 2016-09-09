#[Task 1 Project Management](https://github.com/UDST/activitysim/wiki/Phase-2-Scope-of-Work#task-1-project-management)
  - Elizabeth (@e-lo) is available to review in November.  This should correspond well with our progress on task 10

#[Task 7 Nested Logit](https://github.com/UDST/activitysim/wiki/Phase-2-Scope-of-Work#task-7-nested-logit-choice-model-engine)
  - Completed addition of [LOGIT_TYPE setting](https://github.com/UDST/activitysim/pull/112) for simple simulate models so the user can easily switch between MNL and NL
  - [Documentation updated](https://github.com/UDST/activitysim/pull/114) as well
  - Task complete

#[Task 10 Full Model Run](https://github.com/UDST/activitysim/wiki/Phase-2-Scope-of-Work#task-10-additional-revisions-to-phase-1-implementation)
  - Still waiting on contract amendment from Bill
  - [Improved error handling and reporting](https://github.com/UDST/activitysim/pull/113) when logit utilities are inf or probabilities don't sum to 1.  We now print out the ids the (first 50) offending rows to enable tracing/debugging.
  - Ran for full model run with this additional feature and CDAP is failing for HHs with 17+ members since it is trying to build pandas data frames with 3^17 column (~129m)
  - CDAP is implemented incorrectly - it is supposed to only consider the interactions between up to 5 HH members and then apply simple rules after that
  - We will review the MTC TM1 code and UECs and correct this
  - CDAP currently loops by HHs but this is inefficient
  - We will likely re-implement it as a series of batch vectorized calculations:
    - Person level utility
    - HH level utility
    - Person pairwise utilities for HH size 1
- Person pairwise utilities for HH size 1
- Person pairwise utilities for HH size 1


