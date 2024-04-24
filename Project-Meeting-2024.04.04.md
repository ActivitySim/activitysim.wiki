# Agenda

* Project Admin
  * New [New AMPO webpage](https://research.ampo.org/activitysim) roll-out
* Technical Admin
  * New issues from PSRC, SEMCOG, and SANDAG from PSRC
* Phase 9a Updates


# Meeting Notes

* Project Admin
  * New [New AMPO webpage](https://research.ampo.org/activitysim) available
    1. How to bring to top of Google search - no one really knows how to do this, instead, Jeff will redirect existing pages to the new one
    2. Review and update https://activitysim.github.io _Jeff will get rid of activitysim.github.io and have it redirect to https://research.ampo.org/activitysim_
    3. Review and update https://github.com/ActivitySim/activitysim/wiki
    4. Agency bios for webpage
    5. Press release / AMPO newsletter
    6. Finalize draft plans ([Development Plan](https://docs.google.com/document/d/1Ox5sv9ZmrMnOisByk0c1v5NTDttECWzxmw5o3-bzJS0/edit#heading=h.9hzlxb4o5bmm) and the Road Map [Road Map](https://docs.google.com/document/d/1LbVi_3o9d062ZTTwQc5MefZBybDjeE5eqHUmzCe-Uhg/edit) and [Management and Governance](https://docs.google.com/document/d/1aB5A9V4Wctmc9GoghTgAvMh-bUC_DsxZGh85mn7nVRA/edit#heading=h.290onlnfqvtq))
    7. Create new documents ([scoping process](https://github.com/ActivitySim/activitysim/wiki/Future-Development)).
* Technical Admin
  * New issue from PSRC: [#830  PSRC Model crashes during non_mandatory_tour_frequency when compiling sharrow](https://github.com/ActivitySim/activitysim/issues/830)
  * New issue identified in SEMCOG implementation: [#837 los.py expecting number of TAZs in land use to match length of skim index](https://github.com/ActivitySim/activitysim/issues/837)
  * New issue identified in SANDAG ABM3 implementation: [#841 Non-mandatory tour frequency occasionally removes row from choosers table](https://github.com/ActivitySim/activitysim/issues/841)
  * New issue [#842 overflow in utility term calculation](https://github.com/ActivitySim/activitysim/issues/842)
* Phase 9a Updates
  * The engineering team is close to a runnable BayDAG example model and are working on testing BayDAG with sharrow
  * In updating to Pandas 2.0, there were major runtime problems when running in non-Sharrow mode, possibly due to Eval function. It was decided to not upgrade at this point because it is not critical path for optimization work. 
  * Discussion on Pyarrow versus block memory management
* Planned for Next week
  * Closing out all BayDAG PRs
  * Addressing bug fixes
  * Run BayDAG end-to-end (but may not be sharrow-enabled yet)