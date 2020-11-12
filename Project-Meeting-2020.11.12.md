## 5b/6a Task 1 Project Management ([milestone](https://github.com/ActivitySim/activitysim/milestone/29))
  - Oregon DOT is planning to multithread populationsim for their statewide model and contribute the improvement
  - Discuss a few ActivitySim happenings - support for international users, commercial users, and potential new members

## 5b Task 2 Strategic Planning ([milestone](https://github.com/ActivitySim/activitysim/milestone/24))
  - Joe working on revisions

## 5b Task 10 Support for Three Zone Systems and TVPB ([milestone](https://github.com/ActivitySim/activitysim/milestone/28))
  - For the full scale Marin TM2 example, I corrected the drive transit issue and have traced a couple ODs to check results
  - Added ability to re-trace tap-tap calcs when pre-computed
  - I'm working through the set of review summaries we discussed
  - Jeff added a new submodel step - initialize_los - that pre-computes the tap-to-tap data
  - He's working on the shared memory data structures/access revisions for multiprocessing now
  - In response to Stefan's question last week, I drafted a [DaySim PNR lot choice with ActivitySim](https://github.com/ActivitySim/activitysim/wiki/DaySim-PNR-Lot-Choice) page for discussion

## 6a Task 2 Complete Estimation Mode ([milestone](https://github.com/ActivitySim/activitysim/milestone/30))
  - Newman drafted the non-mandatory tour frequency interaction_simulate larch notebook
  - Newman working on wrapping it with a run_all_steps feature and also revising how the 8 EDBs by person type should be merged into 1 EDB like the other submodels

## 6a Task 3 Telecommute Model in Cooperation with SEMCOG ([milestone](https://github.com/ActivitySim/activitysim/milestone/31))
  - [Telecommute design and links to background docs](Telecommute) posted
  - Any additional comments?
  - I plan to draft spec/example for Blake to start programming

## 6a Task 8 Maintenance and Support ([milestone](https://github.com/ActivitySim/activitysim/milestone/36))
  - Joe setting up a call with current users to learn more about their experience
  - Discuss Clint's ARC [CDAP and Duplicate Time Labels](https://github.com/ActivitySim/activitysim/pull/359) PR
  - Discuss Albab's SEMCOG [joint_tour_destination configs](https://github.com/ActivitySim/activitysim/pull/357) PR