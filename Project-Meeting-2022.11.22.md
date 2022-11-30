# Agenda

- Code acceptance and management
- Task and Code Review Updates

### Admin
* RFP is finalized and will be shared with everyone today.

### Task and Code Review Updates

* [School Escorting](https://github.com/ActivitySim/activitysim/pull/574) and [Flexible Number of Tour and Trip IDs](https://github.com/ActivitySim/activitysim/pull/581) - RSG response to review ongoing.

* [Disaggregate Accessibilities](https://github.com/ActivitySim/activitysim/pull/614) - WSP will wrap this up this week.

* [Shadow Pricing](https://github.com/ActivitySim/activitysim/pull/613) - CS to review.

* [Skim Wrapper](https://github.com/ActivitySim/activitysim/pull/606) - 
  * CS has reviewed.  
  * This PR is a small but distinct change in functionality.  It has no tests itself; but also our platform lacks a mechanism to test this kind of small change.  Testing is dependent on developing a complete model that uses this functionality.
  * WSP will work on the ARC model to fix the UECs to use the correct skim in primary-destination.

* [Sharrow](https://github.com/ActivitySim/activitysim/pull/611) - 
  * RSG review is complete.
  * WSP review in progress (also via profiling stress tests). 
  * CS will address RSG comments. 

* [PTV's Window Installer](https://github.com/ActivitySim/activitysim/pull/600) - 
  * CS to review.  
  * PTV is anxious to get this accepted.

* [Estimation Fix](https://github.com/ActivitySim/activitysim/pull/591) 
  * RSG review pending

* [Random Seed Generator](https://github.com/ActivitySim/activitysim/pull/577)
  * RSG will review Joe's comments

* [Operational Updates](https://github.com/ActivitySim/activitysim/pull/612)
  * Implicit review by WSP via memory profiling.  
  * Prefer formal review/OK to merge.

* ARC Parking location choice model
  * WSP informed that they fixed another bug in the ARC model's parking location choice model.
  * CS will review it. 

### Discussion on Code acceptance and management
* Create a mechanism/policy on how does consortium accept into the core code base and what individual agencies should maintain on their own. Also think about different testing for different code base.  
* CS and others will complete the Ohio long distance model and not integrate it into the activity SIM core yet. Its integration will be done based on the policy, core data management and testing changes made by the consortium.


