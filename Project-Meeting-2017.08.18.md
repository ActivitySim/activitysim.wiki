## Logsums
  - Fully implemented (see [#192](https://github.com/UDST/activitysim/pull/192)) sparse alternatives sets so that duplicate alternatives are dropped (and pick_count recorded) when the sample is initially created, so that logsums are only computed for unique alternatives, and the final interaction simulate only considers unique alternatives. This speeds up logsum computation and final interaction simulate runtimes considerably.
  - Tested the full scale example (all zones, all hhs, all skims) but ran into a [bug](https://github.com/UDST/activitysim/issues/193) that Jeff fixed.  We also experimented with different chunk sizes to get better runtimes while not running into memory problems.
  - Started updating the documentation for the logsums revision and then will merge the pull request once done.  I'll pull from the [design notes](Adding-Logsums).  @Ben to finish.
  
## Project management
  - Updated the [Phase 3 Amendment SOW](https://github.com/UDST/activitysim/wiki/Phase-3-Amendment-Scope-of-Work) and [Progress Report](https://github.com/UDST/activitysim/wiki/Progress-Report-Phase-3) and shared cost estimate for @everyone to review
  - Some discussion about whether we should do multi-processing/threading now instead of [[later|Phase-4-Scope-of-Work]], but we decided to continue with the workplan we have since we're building the software with chunking, which is the foundation for multi-processing/threading.
  - @Lisa, Wu to check on funding for FY2018; SFCTA, ARC are a go; PSRC needs to wait until July 2018
  - Once the scope is final, @Bill will send the FY2018 invoice to the partners
  - @Joe, Wu talked with MWCOG and they are interested in joining, but probably not for a little while.  They are working through a model update strategic plan which has an ABM development project in around 3 years, and then 2 years for ABM deployment.  This works well with the ActivitySim project since the platform will be ready for prime time by then.
  - @Bill, Guy will share ActivitySim at the AMPO travel modeling working group meeting.  They can use the Planning Apps [[slides|ActivitySim_TRBPA.pptx]] as a starting point.  The conference is 9/25-26 in Washington DC.
  - I'll starting planning two TRB meetups again this year - an informal get together and a scoping meeting

## Multiple zone systems
  - @Wu still needs to update the [tests](https://github.com/UDST/activitysim/wiki/Multiple-Zone-Systems-Tests) page
  - We should try and wrap up this work soon.  The contract ends in Jan 2018.