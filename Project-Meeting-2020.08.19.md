## Task 1 Project Management ([milestone](https://github.com/ActivitySim/activitysim/milestone/23))
  - Fixed a coefficients lookup [bug](https://github.com/RSGInc/activitysim/commit/e959ba76a076303d991ccd4dea9f23b58b15f03a) for university tour mode choice that was introduced when separating data from coefficients for estimation.  The meaning of school in TM1 was overloaded - sometimes it meant school (both k-12 and univ) and sometimes it meant just k-12.  We should eventually clean this up entirely throughout the system.
  - Briefly discuss plan for responding to community questions like [#326](https://github.com/ActivitySim/activitysim/issues/326).  Maybe PSRC can help?

## Task 2 Strategic Planning ([milestone](https://github.com/ActivitySim/activitysim/milestone/24))
  - [Draft strategic development and contribution plan](https://docs.google.com/document/d/1EJp4QSi4kbSXnxwmJYGV2NWCm4dfP5RSbE5vkDioD94/edit?usp=sharing) updated based on comments
  - This version is much stronger than the previous version
  - We're discussing later today and tomorrow

## Task 10 Support for Three Zone Systems and TVPB ([milestone](https://github.com/ActivitySim/activitysim/milestone/28))
  - Three zones and TVPB working through tour mode choice for the simple test example
  - Running slower than one/two zone systems but this is expected at this time
  - We discussed some improvements to the design/specification and Jeff is working on those
  - Will soon be turning our attention to performance / caching needs
  - Lisa and I coordinating on the TM2 tour mode choice data prep
