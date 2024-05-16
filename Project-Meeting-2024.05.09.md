# Agenda
* Project Admin
* Visualization
  * PSRC model validation notebooks
  * SFCTA use of SimWrapper
  * SimWrapper for matrices ("skimwrapper")
* Technical updates

# Meeting Notes
### Project Admin
* There will be another partners-only meeting regarding Phase 9b.
* Agencies should be receiving paperwork for their next fiscal year contracts.
### Technical updates (discussion if there is time):
  - [Trip destination alternatives preprocessor](https://github.com/ActivitySim/activitysim/issues/868) is not quite solved, [@dhensle](https://www.github.com/dhensle) and [@jpn--](https://www.github.com/jpn--) working on a solution
  - SANDAG ABM3 runs and gives same (test) results with and without sharrow, no skips, up until trip destination
  - Draft PR [#870](https://github.com/ActivitySim/activitysim/pull/870) implements explicit chunking for all interaction models.
  - [@i-am-sijia](https://www.github.com/i-am-sijia) [confirms skim load time](https://github.com/ActivitySim/sandag-abm3-example/issues/8#issuecomment-2099456452) using non-sharrow / legacy SkimDictionary code loads regular ZLIB compressed OMX skims to memory for ABM3 in 20 minutes.