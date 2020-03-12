## Goal
To develop a system for ensuring cooperative management of a shared AB modeling software platform, ActivitySim.

## Idea
A contribution (i.e. pull request) to ActivitySim runs registered models against the code to ensure revisions are desired:

  - registered models in the core repository
    - Tm1_example
    - Tm1_estimation
    - Tm1_multiple_zone
    - Etc.

  - registered models in partner repositories
    - ARC
    - SEMCOG
    - SANDAG Cross Border
    - Etc.

All must pass their test(s) before acceptance of the contribution (i.e. the pull request is merged and an update released).

## Notes 
  - Inclusion in the system is part of consortium membership.  
  - This is similar to the [DaySim test system](https://github.com/RSGInc/DaySim/wiki/docs/Daysim_CI_TRB_Poster.pdf) and [maintenance plan](https://github.com/RSGInc/DaySim/wiki/Maintenance).  
  - The details, including a scope for developing the system, setuping up a maintenance plan, etc. still need to be worked out.
