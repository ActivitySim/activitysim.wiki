## Task 1 Project Management ([milestone](https://github.com/ActivitySim/activitysim/milestone/23))
  - Discuss comments and revisions to [Phase 6a draft scope](https://docs.google.com/document/d/1c7HSfzKQSSyY20tYgYA-9G3xmOunYntzcmC1AzD5eyo/edit?usp=sharing) 
    - When we extended the estimation mode task beyond the scoped mode choice and destination choice submodel examples, we completed the Python code changes to read survey files, override choices, write estimation data bundles, and restructured the expression files.  We did not create larch estimation examples for each additional submodel.  
    - For the complete estimation mode for trip models task, let me think some more about the larch estimation integration examples for the other submodels.
    - I'll make a few more revisions to the scope and share mid next week for discussion on Friday
  - Need to finalize PR [#323](https://github.com/ActivitySim/activitysim/pull/323) to fix min inbound departure times
  - MWCOG is learning ActivitySim and suggests we [autocalculate chunksize](https://github.com/ActivitySim/activitysim/issues/317) because its model would be run by several regional partners with different machine specs and needs and figuring out the right setting will be tricky for users

## Task 2 Strategic Planning ([milestone](https://github.com/ActivitySim/activitysim/milestone/24))
  - Reviewed relevant information from peer projects like matsim, astropy, visioneval
  - Making some progress on the strategic development and contribution plan outline [here](https://docs.google.com/document/d/1EJp4QSi4kbSXnxwmJYGV2NWCm4dfP5RSbE5vkDioD94/edit?usp=sharing)

## Task 3 Two Zones ([milestone](https://github.com/ActivitySim/activitysim/milestone/25))
  - Need to work on documentation 

## Task 9 Estimation Mode ([milestone](https://github.com/ActivitySim/activitysim/milestone/27))
  - Need to finish updating the examples and tutorials to use the example distribution system

## Task 10 Support for Three Zone Systems and TVPB ([milestone](https://github.com/ActivitySim/activitysim/milestone/28))
  - Team discuss ideas for a more complete test example to really exercise performance, memory usage, and other issues
  - We're working on the design for downstream models to use the new data structures

