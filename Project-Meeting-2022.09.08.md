# Agenda
 - Update on all Phase 7 tasks
 - Participants for AMPO Conference

# Action Items
* Jeff to make a first pass at proposed changes to the governance documentation to better reflect what we do now. This will be brought to the consortium to decide whether or not what we do now is the best path forward and that the document should be updated.
* Jeff to schedule a consultant bench meeting to discuss who is available to code review Task 8: Flexible Number of Tours and Stops pull request. 

# Meeting Notes
## Phase 7 task updates
### Task 1: General Project Management
- [PR #592](https://github.com/ActivitySim/activitysim/pull/592)
- A variety of non-core changes have been made to modernize the package's supporting infrastructure: 
  - setuptools: setup.py ▶️ pyproject.toml
  - version numbering: bumpversion (manual script) ▶️ setuptools_scm (automatic based on git tags with intermediate values)
  - continuous integration testing: travis ▶️ github actions (parallel testing, each test can run longer than 1 hour, free)
  - docs: sphinx_rtd_theme ▶️ pydata_sphinx_theme (adds versioning to docs)
  - add `prototype_mwcog` example
- A question was raised about how we define a new release/version of ActivitySim.
  - There are technical steps required to release an official version, which is documented [here](https://github.com/ActivitySim/activitysim/blob/main/HOW_TO_RELEASE.md): 
  - On the administrative side, project management needs to approve a release and put it to a vote for the consortium. The process is documented in the [governance documentation](https://github.com/ActivitySim/activitysim/wiki/Governance#decision-making). However, this document isn't always consistent with how we actually work. At some point, it would be worth reviewing this document and updating as needed, to reflect real and practical process that we have or would like to implement. 

### Task 2: Sharrow (1-zone)
- [PR #579](https://github.com/ActivitySim/activitysim/pull/579)
- Code review comments in from @dhensle

### Task 3: Sharrow 2 & 3 Zone Models
- [PR #599](https://github.com/ActivitySim/activitysim/pull/599)
- Code runs. 2 zone systems work great.  3 zone systems run but need additional debugging to validate results.
- Currently does not pass the prototype_sandag_xborder tests.  Code runs without crash but results do not match the non-sharrow outputs.  However, in diagnosing this problem, it was discovered that this model is unstable in prior versions.  The older non-sharrow code gives different outcomes when the model is run with different numbers of processes.  A [new issue](https://github.com/ActivitySim/activitysim/issues/598) has been opened for this pre-existing bug.

### Task 4: Sharrow Time Windows
- PR by Sept 13th

### Task 5: School Pickup
- [PR #574](https://github.com/ActivitySim/activitysim/pull/574)
- Under active review by @JoeJimFlood

## Presentation provided for status updates of Tasks 6-8: 
[consortium_update_9-7-2022.pptx](https://github.com/ActivitySim/activitysim/files/9559053/consortium_update_9-7-2022.pptx)

### Task 6: Disaggregate Accessibility
- PR by August 31st

### Task 7: Shadow Pricing
- PR by Sept 30th
- RSG to make preliminary review of runtime performance
- RSG hopes to have more results to share by next Thursday, but will confirm by Wednesday if they have generated enough results to share. 

### Task 8: Flexible Number of Tours and Stops
- [PR #581](https://github.com/ActivitySim/activitysim/pull/581)
- Extended to 4 outbound and 3 inbound stops
- Modified trip scheduling probabilities for additional stops/trips after extension
- Nobody assigned to review. ACTION ITEM: Jeff to put together a group meeting to discuss who has available resources.

## Other
- [PR #600](https://github.com/ActivitySim/activitysim/pull/600) Windows installer, contributed by PTV
- [PR #577](https://github.com/ActivitySim/activitysim/pull/577) Fix to control reproducible random seeding correctly
- [PR #584](https://github.com/ActivitySim/activitysim/pull/584) Dependabot warning of a security issue with numpy < 1.22
- Various issues RSG has uncovered with using estimation mode. [#591](https://github.com/ActivitySim/activitysim/pull/591) [#595](https://github.com/ActivitySim/activitysim/issues/595) [#596](https://github.com/ActivitySim/activitysim/issues/596) [#597](https://github.com/ActivitySim/activitysim/issues/597)
