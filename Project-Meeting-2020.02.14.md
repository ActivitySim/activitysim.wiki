## Project Management ([milestone](https://github.com/ActivitySim/activitysim/milestone/23))
  - @Bill discuss AMPO admin and contracting update
    - MetCouncil confirmed membership
    - Will now re-circulate MOA for signature
    - @Joe, Ben, Bill final review 5B amendment so we can soon issue an NTP
    - Check AMPO budget related to website needs 
  - @Joe, @Alex discuss website improvements
    - @Joe working on update plan for the [website](https://activitysim.github.io/)
    - @Alex drafted updated wiki setup:
      - [New wiki home](https://github.com/ActivitySim/activitysim/wiki/New-Home-Page)
      - [Current Development](https://github.com/ActivitySim/activitysim/wiki/Current-Development)
      - Improved [future features/work](https://github.com/ActivitySim/activitysim/wiki/Future-Features)
    - @Team review and comment via the [Issue](https://github.com/ActivitySim/activitysim/issues/292)
  - Releases
    - Released [version 0.9.2](https://github.com/ActivitySim/activitysim/releases)
    - Fixed an activitysim [issue](https://github.com/ActivitySim/activitysim/issues/296) due to the latest version of pandas
    - Fixed a populationsim [issue](https://github.com/ActivitySim/populationsim/issues/108) due to the latest version of ortools
    - We should add TravisCI testing for Windows since many users are on Windows and some things are a little different than on Mac/Linux, see [#297](https://github.com/ActivitySim/activitysim/issues/297)
    - Reminder that we need maintenance budget in upcoming phases of work
  - @Ben talked with [TransLink](https://www.translink.ca/) and [BEAM](http://beam.lbl.gov/) about using ActivitySim

## Task 4 I/O Improvements ([milestone](https://github.com/ActivitySim/activitysim/milestone/19))
  - Documentation updates done for [saving of logsums revisions](https://github.com/ActivitySim/activitysim/pull/298)

## Task 5 TNCs ([milestone](https://github.com/ActivitySim/activitysim/milestone/20))
  - [Taxi, single TNC, shared TNC](https://github.com/RSGInc/activitysim/commit/4cf3dab980bcd7280f1ae07f5460d6140b84cd17) working; need to run full example to summarize results and also update docs
  - Improved stable random number generation for destination choice sampling by adding ability to [broadcast random numbers](https://github.com/RSGInc/activitysim/commit/7b0c33206b8a6c9ef7e224bb3c3ed835f367cecb) across alternatives
  - We're standing up version 1 of TNC support under this task with the expectation that we may revisit the approach to TNCs modeling in a later phase of work when we have better data.  SANDAG also uses the lognormal wait times by density bins approach.  We could add the TNC2.0 task to Alex's future features / roadmap page.
  - This feature is just TNCs (and not AVs).  AVs may be added later.
  - Reached out to Ohio DOT about CT-RAMP 2 approach for TNCs and they will soon respond

## Task 6 Model Developer Tutorial ([milestone](https://github.com/ActivitySim/activitysim/milestone/21))
  - We'll discuss this next week, Friday 2/21
  - Working on cool [command line tool](https://github.com/RSGInc/bca4abm/issues/109) to distribute the example to make the tutorial/user experience better.  Testing with the bca tool (as part of another project) and then let's create for ActivitySim.  