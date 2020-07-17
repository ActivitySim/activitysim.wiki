## Task 1 Project Management ([milestone](https://github.com/ActivitySim/activitysim/milestone/23))
  - Finalize [Phase 6a scope](https://docs.google.com/document/d/1c7HSfzKQSSyY20tYgYA-9G3xmOunYntzcmC1AzD5eyo/edit?usp=sharing)
    - Alex is comfortable with the updates
    - Joe and I discussed adding Jeff Newman, the larch author, to the team to help with the estimation work and I discussed with Jeff and he's onboard.  I shifted some hours from Binny and the task cost increased a few thousand dollars.
  - Zephyr tutorial now planned for Monday, September 14th from 10:00 - 11:30 Pacific
  - Closed PR [#323](https://github.com/ActivitySim/activitysim/pull/323) to fix small min inbound departure times issue since the PR was to master and we're working on develop + it included some fixes already in the develop branch
  - Opened PR [#325](https://github.com/ActivitySim/activitysim/pull/325) from RSG develop to ActivitySim develop for recent work.  Still working on website docs, but plan to finish soon and then pull for your review
  - SEMCOG team has built a calibration notebook that we'd like to share with the agency partners
  - Move the meeting time so Jeff can attend 

## Task 2 Strategic Planning ([milestone](https://github.com/ActivitySim/activitysim/milestone/24))
  - Reviewed relevant information from peer projects like [matsim](https://matsim.org/), [astropy](https://www.astropy.org/), [visioneval](https://visioneval.org/)
  - Making some progress on the strategic development and contribution plan outline [here](https://docs.google.com/document/d/1EJp4QSi4kbSXnxwmJYGV2NWCm4dfP5RSbE5vkDioD94/edit?usp=sharing)

## Task 3 Two Zones ([milestone](https://github.com/ActivitySim/activitysim/milestone/25))
  - Need to work on documentation 

## Task 6 Model Developer Tutorial ([milestone](https://github.com/ActivitySim/activitysim/milestone/21))
  - Ran all tutorials again to make sure everything works with the latest code and made a few updates for the upcoming PR to ActivitySim develop

## Task 10 Support for Three Zone Systems and TVPB ([milestone](https://github.com/ActivitySim/activitysim/milestone/28))
  - *get_tvpb_logsum* now computes logsums on demand for *interaction_sample_simulate*, which means it returns drive transit logsums for expressions like *tvpb_logsum_odt['DTW'] + tvpb_logsum_dot['WTD']* in work/school location choice
  - Do we have any technical questions from last time?  
  - Discuss the need for a more complete example test data setup for exercising the functionality