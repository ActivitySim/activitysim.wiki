## Project Management ([milestone](https://github.com/ActivitySim/activitysim/milestone/23))
  - Reviewed ARC's PRs and accepted with a note about increasing test coverage
  - Team + ARC/Clint discussed contribution process and the need to specify a test (coverage) plan
    - Maybe we draft it as part of Phase 5b [Task 2](https://github.com/ActivitySim/activitysim/wiki/Phase-5-Scope-of-Work#task-2-strategic-development-and-contribution-plan)?
  - Another PR coming soon from Clint; @Ben to review 
  - Move Jan 3 meeting to the 10th and shift all calls a week
  - ActivitySim TRB meetup Sunday night starting at 8pm at City Tap House
  - ActivitySim TRB project management committee meeting Tuesday 11am at AMPO and call-in will be provided. Draft meeting agenda: 
    - Admin / contracting / new members / outreach
    - Approach to modeling TNCs
    - Review Phase 5B scope and discuss contribution coordination

## Task 4 I/O Improvements ([milestone](https://github.com/ActivitySim/activitysim/milestone/19))
  - @Blake working on input reader and write a simple travel survey database output improvements 
  - @Jeff working on adding the ability to get the logsum when a choice is a made
  - @Blake soon start on adding tour and trip annotation processors for adding skim data like distance to output files

## Task 5 TNC ([milestone](https://github.com/ActivitySim/activitysim/milestone/20))
  - @Ben reviewed DaySim and CT-RAMP TM1.5 setups and preparing spec to discuss
  - Will include review of DaySim and TM1.5 approaches
  - @Dennis check on TourCast approach for inclusion in review
  - Our task design meeting will be part of our TRB meeting

## Task 8 PopSim Integration ([milestone](https://github.com/ActivitySim/activitysim/milestone/22))
  - @Blake and @Ben transferred repo to ActivitySim, updated all docs and websites, better separated ODOT products from PopSim products, and posted [package](https://pypi.org/project/populationsim/) to pypi
  - For SEMCOG ABM, @JilanChen, put the converter code that converts popsim household and persons to activitysim households and persons in an activitysim household and person annotation step as opposed to a stand alone script since it is likely useful to other users