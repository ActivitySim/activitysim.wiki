## Logsums
  - Fully implemented (see [#192](https://github.com/UDST/activitysim/pull/192)) sparse alternatives sets so that duplicate alternatives are dropped (and pick_count recorded) when the sample is initially created, so that logsums are only computed for unique alternatives, and the final interaction simulate only considers unique alternatives. This speeds up logsum computation and final interaction simulate runtimes considerably.
  - Tested the full scale example (all zones, all hhs, all skims) but ran into a [bug](https://github.com/UDST/activitysim/issues/193) that Jeff fixed.  We also experimented with different chunk sizes to get better runtimes while not running into memory problems.
  - Started updating the documentation for the logsums revision and then will merge the pull request once done.  I'll pull from the [design notes](Adding-Logsums).  @Ben to finish.
  
## Project management
  - Updated the [Phase 3 Amendment SOW](https://github.com/UDST/activitysim/wiki/Phase-3-Amendment-Scope-of-Work) and [Progress Report](https://github.com/UDST/activitysim/wiki/Progress-Report-Phase-3) and shared cost estimate for review
  - How are we doing on speeding up funding for the Phase 3 amendment?
  - @Joe, Wu update us on outreach to interested MPOs
  - I'd like to plan two TRB meetups again this year - an informal get together and a scoping meeting.  Any thoughts or schedule restrictions?

## Multiple zone systems
  - @Wu still needs to update the [tests](https://github.com/UDST/activitysim/wiki/Multiple-Zone-Systems-Tests) page