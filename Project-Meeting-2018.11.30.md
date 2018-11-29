## Multi-processing 
  - Ran 100% sample full scale example in 59 minutes on one Azure machine with 64 processors and 432GB RAM
  - Cost was $5 and max RAM usage was 242GB (see below)
  - Coding largely complete, just inline docs and some settings clean-up required
  - Added three new example configurations, see [dev](https://github.com/ActivitySim/activitysim/tree/dev):
    - mp - multi-processing setup
    - azure - Azure cloud based setup
    - stride - separate machines setup (but not really ready for use since incomplete)
  - Before TRB, will run on the 128 processor 2TB RAM setup as well
  - Need to work on user documentation next, and then do a pull request (and release)

![](images/azure.png)

## Shadow pricing
  - Started reviewing existing code and draft plan, see [Task 3](https://github.com/ActivitySim/activitysim/wiki/Phase-4-Scope-of-Work#task-3-shadow-pricing)
  - Drafted a rough prototype this week