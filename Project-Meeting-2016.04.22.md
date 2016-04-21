## [Getting started tutorial](https://github.com/UDST/activitysim/issues/60)
* Draft updated [website](https://udst.github.io/activitysim) ready for review.  The website was significantly revised, including more than just a getting started tutorial.  Please review and then we can discuss next steps on Friday.   
* Updated the example to use the new SF 25 zone example data since this is a much better example

## [Large scale performance test](https://github.com/UDST/activitysim/issues/61)
* Code revisions from branch [large-scale-test](https://github.com/UDST/activitysim/tree/large-scale-test) merged into master.  This branch runs the current set of sub-models with all skims, purposes, and without bugs
* Created SF county only example test inputs and [checked-in scripts](https://github.com/UDST/activitysim/pull/77).  This example makes testing easier and more comprehensive.
* Updated tests to use 25 zone SF county example instead of previous distance only skim + escort purpose only
* Still working on understanding/fixing performance problems for Skims3D; it appears it is re-reading and re-building 3D arrays a number of times and this is slow; also we forced garbage collection, which really helped.
* Now we have a cached version and a re-reading and re-building version that actually works with the full set of skims, purposes, and modes.  Jeff (@toliwaga) to update [issue]((https://github.com/UDST/activitysim/issues/61)

## Project management
* Updated MTC's [box account](https://mtcdrive.app.box.com/v/activitysim) with multiple sets of example data and all OMX skims so a user can run the example as described in the tutorial.  We now have four examples/tests:
    * Previous distance only matrix skims with all HHs
    * SF county zones and HHs
    * SF 25 zones with up to 5000 HHs - this is now our example and test
    * Full set of zones and HHs
* Reorganized and updated the [project wiki](https://github.com/UDST/activitysim/wiki) now that the website is up and running.  I made significant updates to the [progress report](https://github.com/UDST/activitysim/wiki/Progress-Report-Phase-2) based on our understanding of missing features and components to implement in Phase 2.
* Transferred the [activitysim pypi website] (https://pypi.python.org/pypi/activitysim) to RSG and updated the meta data.  
* Updated and merged in to the master the trip-mode-choice that Fletcher was working on
* Updated the licensing header in the source files to simply refer to the master license file instead
* Let's discuss getting together at ITM.  Maybe drinks after dinner one night?
* Let's discuss getting started on [task 3](https://github.com/UDST/activitysim/wiki/Phase-2-Scope-of-Work#task-3-skim-handling-suitable-for-large-set-of-skims)