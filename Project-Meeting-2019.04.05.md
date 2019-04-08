## Verification
  - See the [verification](Verification) table for the current summaries
  - All submodels have now been reviewed
  - Issues we fixed since our last call:
    - School location, preschool kids now go to school
    - CDAP, fixed some expression errors (note TM1 has a preschool age UEC error we should fix)
    - Mand tour freq, preschool kids can only have 1 school tour
    - Non-mand tour freq, fixed a couple expression errors
    - Fixed use of tour IN_PERIOD and OUT_PERIOD settings (they were flipped)
    - Fixed school location default end period for logsums
    - Added worker free parking eligible model
    - Added parking costs to tour and trip mode choice
    - Fixed pyyaml dependency update 
  - Still to do:
    - Update CDAP person participation selection to be random for remaining persons [#256](https://github.com/ActivitySim/activitysim/issues/256)
    - Allow for grade school segment to not be shadow priced [#255](https://github.com/ActivitySim/activitysim/issues/255)
    - Review VOT distribution and nmtf results in more depth
    - Re-run TM1 with comparable setup:
      - fix accessibility transit round trip path is available bug 
      - fix CDAP grade school age bug (and fix in ASIM as well)
      - set all zones with short walk transit
      - Turn off indiv non-man tour freq extension
    - Update summaries, re-review, repeat
    - Release updated version of the code, docs, etc and post package to pypi

## Project admin
  - Topics pushed to next time
    - Discuss visualization options and possible future additions to our toolkit
    - Discuss TRB workshop planning