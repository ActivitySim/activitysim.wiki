# Agenda

- Admin
  - Security Changes
    - Require 2FA for all GitHub collaborators
    - Move wiki to a second location
- Task and Code Review Updates

### Outstanding Task and Code Review Updates

#### Maybe ready to merge?

- [Disaggregate Accessibilities](https://github.com/ActivitySim/activitysim/pull/614) 
  - Comments appear to be addressed, ready to merge?
- [ARC Parking location choice model](https://github.com/ActivitySim/activitysim/pull/622) 
  - PR lacks testing to prove a bug is fixed.  Existing tests ~~likely~~ [don't actually exercise the buggy code](https://github.com/ActivitySim/activitysim/pull/622#issuecomment-1352399383).  
  - Accept and defer proper testing to Phase 8, or do we demand testing to accept this bug fix?

#### Still needs something

- [School Escorting](https://github.com/ActivitySim/activitysim/pull/574) 
  - Awaiting post-process to force all escorted trips to have same mode.
- [Shadow Pricing](https://github.com/ActivitySim/activitysim/pull/613) 
  - RSG testing a fix to the bug identified by CS
- [Estimation Fix](https://github.com/ActivitySim/activitysim/pull/591) 
  - RSG review ongoing
- [Sharrow](https://github.com/ActivitySim/activitysim/pull/611) 
  - Most RSG review comments have been addressed.
  - Awaiting review/ok from WSP
- [Skim Wrapper](https://github.com/ActivitySim/activitysim/pull/606) 
  - Implementing the changes in ARC model. Needs corresponding changed config file for testing.
  - CS to address the changes required to make it compatible with sharrow. 
- [Operational Updates](https://github.com/ActivitySim/activitysim/pull/612)
  - WSP review pending.  

### Merged PRs
- [Flexible Number of Tour and Trip IDs](https://github.com/ActivitySim/activitysim/pull/581)
- [PTV's Window Installer](https://github.com/ActivitySim/activitysim/pull/600) 
- [Random Seed Generator](https://github.com/ActivitySim/activitysim/pull/577) 
- [Fix for Pandas 1.5 compatibility](https://github.com/ActivitySim/activitysim/pull/629)

### Memory Profiling
 - Error preventing profiling of MWCOG model on Windows has been addressed. 



## Notes:
### Admin:
- CS requested everyone who has access to the activity sim code to activate 2FA 
- CS suggested moving the activity sim wiki to a new repository to limit the access to people who can edit the activity sim code. Action Item: CS will move the activity sim wiki to the new repository. 

### Task and Code Review Updates
- [Disaggregate Accessibilities](https://github.com/ActivitySim/activitysim/pull/614): Accessibilities: WSP comments addressed. WSP pointed out that disaggregate accessibilities is tested with only 1 zone MTC extended model but not the 2-zone model. RSG agreed to include SANDAG placeholder 2-zone model to test disaggregate accessibilities. Action Item: RSG will add the test case for 2-zone system.
- [ARC Parking location choice model](https://github.com/ActivitySim/activitysim/pull/622): CS pointed out that the test wasn’t actually testing the parking location choice fix. They suggested scripting the test as part of phase 8. WSP confirmed that the fix is working when they tested the model on their end with larger sample size. Consortium agreed to accept the pull request and leave the unit testing for the future but doesn’t have to address it instantly. 
- [School Escorting](https://github.com/ActivitySim/activitysim/pull/574): RSG is still working on it. 
- [Shadow Pricing](https://github.com/ActivitySim/activitysim/pull/613): RSG fixed the bug. CS review ongoing.
- [Estimation Fix](https://github.com/ActivitySim/activitysim/pull/591): RSG review ongoing
- [Sharrow](https://github.com/ActivitySim/activitysim/pull/611): Most RSG review comments have been addressed. Awaiting review/ok from WSP
- [Skim Wrapper](https://github.com/ActivitySim/activitysim/pull/606): CS review ongoing.
- [Operational Updates](https://github.com/ActivitySim/activitysim/pull/612): WSP review ongoing.  

## Memory Profiling [Uploading ActivitySim Memory Profiling Task – Process Update 12-15-2022.pptx…](Presentation)

- WSP is able to run MWCOG model
- WSP did two runs – 5% and 25% household sample rate
- Both runs have very similar memory patterns throughout the runtime. 
- The string data types in the choosers table are also using a lot of memory (mandatory tour scheduling)
- WSP will provide the memo by end of the calendar year. 






