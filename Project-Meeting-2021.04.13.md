## Technical Meeting
  - Issues review
  - Should we present or are there any ActivitySim related presentations at the [TRB Planning Applications](https://trb.secure-platform.com/a/page/trbapplications) and/or [AMPO Annual conference](https://ampo.org/news-events/ampo-annual-conference/)?
  - Discuss updated [transit pass ownership model ](presentations/transit_pass_estimation_results_2021_04_12.pptx)
  - Release just about ready to go, still need to document pre-sampling feature and settings file inheritance, [#411](https://github.com/ActivitySim/activitysim/issues/411)
  - Task 7 usability issues plan:
    - Improve RAM/chunking settings, [#406](https://github.com/ActivitySim/activitysim/issues/406)
      - Switch from chunk_size parameter to available_memory parameter (say 56GB) and let ActivitySim figure out the appropriate chunk_size given the number of processors specified
    - Print info about no alternative found, [#404](https://github.com/ActivitySim/activitysim/issues/404)
    - Turn off restarting if desired, [#405](https://github.com/ActivitySim/activitysim/issues/405)
