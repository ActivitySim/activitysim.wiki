# Agenda
* Project Admin
* Visualization
  * PSRC model validation notebooks
  * Examples of SimWrapper use?
* Technical updates (discussion if there is time):

  - [Trip destination alternatives preprocessor](https://github.com/ActivitySim/activitysim/issues/868) is not quite solved, [@dhensle](https://www.github.com/dhensle) and [@jpn--](https://www.github.com/jpn--) working on a solution
  - SANDAG ABM3 runs and gives same (test) results with and without sharrow, no skips, up until trip destination
  - Draft PR [#870](https://github.com/ActivitySim/activitysim/pull/870) implements explicit chunking for all interaction models.