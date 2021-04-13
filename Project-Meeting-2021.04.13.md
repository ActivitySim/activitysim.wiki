## Technical Meeting
  - Issues review
  - Release just about ready to go, still need to document pre-sampling feature and settings file inheritance, [#411](https://github.com/ActivitySim/activitysim/issues/411)
  - [Transit pass ownership model update](presentations/transit_pass_estimation_results_2021_04_12.pptx)
  - Task 7 usability issues planning:
    - Improve RAM/chunking settings, [#406](https://github.com/ActivitySim/activitysim/issues/406)
      - Switch from chunk_size parameter to availalble_memory (say 56GB) and let ActivitySim figure out the appropriate chunk_size given the number of processors specified
    - Print info about no alternative found, [#404](https://github.com/ActivitySim/activitysim/issues/404)
    - Turn off restarting if desired, [#405](https://github.com/ActivitySim/activitysim/issues/405)