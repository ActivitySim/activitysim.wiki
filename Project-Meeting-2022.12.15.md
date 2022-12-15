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

