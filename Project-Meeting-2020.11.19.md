## 5b/6a Task 1 Project Management ([milestone](https://github.com/ActivitySim/activitysim/milestone/29))
  - Anything to discuss?

## 5b Task 2 Strategic Planning ([milestone](https://github.com/ActivitySim/activitysim/milestone/24))
  - Discuss Joe's revisions to [V3](https://docs.google.com/document/d/1Ox5sv9ZmrMnOisByk0c1v5NTDttECWzxmw5o3-bzJS0/edit)
  - Adding a bunch of comments that request: 1) a more complete articulation of the set of changes that people may wish to make; and 2) a more complete description of how the ActivitySim methods ("exposing settings, etc) facilitate making these changes.
  - Reordering the sections to move "Managing contributions from others" above "Maintaining support for multiple model implementations"
  - Moving the test system discussion to the end of the "Maintaining support for multiple model implementations" section
  - Adding an example that starts to illustrate the types of changes that people would need to make to implement a significant enhancement

## 5b Task 10 Support for Three Zone Systems and TVPB ([milestone](https://github.com/ActivitySim/activitysim/milestone/28))
  - Multiprocessing working with both initialize_tvpb (which builds the tap_tap_utility ‘skims’) and tour_mode_choice (and with all models for the little 3-zone test dataset)
  - Now working on tests and will commit later today/tomorrow and then I'll run the full scale example
  - For discussion, here's what the model steps looks like

```
models:
  - initialize_landuse
  - initialize_households
  - initialize_tours
  # --- STATIC cache prebuild steps
  # single-process step to create attribute_combination list
  - initialize_los
  # multi-processable step to build STATIC cache
  # (this step is a NOP if cache already exists and network_los.rebuild_tvpb_cache setting is False)
  - initialize_tvpb
  # ---
  - tour_mode_choice_simulate
  - write_data_dictionary
  - track_skim_usage
  - write_tables
  - write_summaries
 
multiprocess_steps:
  - name: mp_initialize
    begin: initialize_landuse
  - name: mp_tvpb
    begin: initialize_tvpb
    num_processes: 4
    chunk_size: 0
    slice:
      tables:
        - attribute_combinations
  - name: mp_mode_choice
    begin: tour_mode_choice_simulate
    #num_processes: 2
    #chunk_size: 0
    slice:
      tables:
        - households
        - persons
        - tours
  - name: mp_summarize
    begin: write_data_dictionary
```

## 6a Task 2 Complete Estimation Mode ([milestone](https://github.com/ActivitySim/activitysim/milestone/30))
  - Newman working on the run_all_steps feature with the revised one EDB for all person types for non-mandatory tour frequency interaction_simulate

## 6a Task 3 Telecommute Model in Cooperation with SEMCOG ([milestone](https://github.com/ActivitySim/activitysim/milestone/31))
  - [Telecommute design and links to background docs](Telecommute) posted
  - Drafted example shared Tuesday
  - Currently working on how/where to do the work_away_from_home work location extension model in the model steps

## 6a Task 8 Maintenance and Support ([milestone](https://github.com/ActivitySim/activitysim/milestone/36))
  - Any updates on Joe talking with Beam/LBL, BYU, Toledo, Caliper?
  - Need to review Clint's ARC [CDAP and Duplicate Time Labels](https://github.com/ActivitySim/activitysim/pull/359) PR
  - Need to review Albab's SEMCOG [joint_tour_destination configs](https://github.com/ActivitySim/activitysim/pull/357) PR