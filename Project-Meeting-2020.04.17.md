## Task 1 Project Management ([milestone](https://github.com/ActivitySim/activitysim/milestone/23))
  - Discuss draft Phase 6 scoping Google doc [here](https://docs.google.com/spreadsheets/d/1wB_8HGpmtXL9vvysYdEItYyVMvw73r9FuRH3P-_bfEo/edit?usp=sharing)
    - Comments due today
    - First prioritization due 4/24
  - ITM [postponed](http://www.cvent.com/events/trb-8th-innovations-in-travel-modeling-conference/event-summary-411292339ce9482b9caa1fc898fc1a9e.aspx)
  - Fixed a couple small issues for SEMCOG so a PR is coming soon
    - very large input household ids and a person id sorting issue

## Task 2 Strategic Planning ([milestone](https://github.com/ActivitySim/activitysim/milestone/24))
  - Discuss strategic development and contribution plan outline [here](https://docs.google.com/document/d/1EJp4QSi4kbSXnxwmJYGV2NWCm4dfP5RSbE5vkDioD94/edit?usp=sharing)
    - Comments due today

## Task 4 I/O Improvements ([milestone](https://github.com/ActivitySim/activitysim/milestone/19))
  - No updates

## Task 5 TNCs ([milestone](https://github.com/ActivitySim/activitysim/milestone/20))
  - No updates

## Task 6 Model Developer Tutorial ([milestone](https://github.com/ActivitySim/activitysim/milestone/21))
  - Working on Jupyter notebook recipes

## Task 9 Estimation Mode ([milestone](https://github.com/ActivitySim/activitysim/milestone/27))
  - Currently working on additional submodels, joint tours and non-mandatory tours
    - Submodels completed 
      - school_location
      - workplace_location
      - auto_ownership_simulate
      - free_parking
      - cdap_simulate
      - mandatory_tour_frequency
      - mandatory_tour_scheduling
      - joint_tour_frequency
      - joint_tour_composition
      - (still to do)
      - tour_mode_choice_simulate
      - (still to do)
  - Working on larch integration
    - Working with package author, Jeff Newman
    - Identified some improvements for integration
      - Factor out compound coefficients in tour mode choice
      - Put nesting coefficients in the coefficients file and reference in yaml
    - Will have model re-estimation recipes in our recipe book
      - Auto ownership and destination choice drafted
      - Working on nested mode choice
       