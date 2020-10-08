## 5b/6a Task 1 Project Management ([milestone](https://github.com/ActivitySim/activitysim/milestone/29))
  - Technical calls going well, any feedback?
  - Let's discuss getting started on the [6a scope](https://github.com/ActivitySim/activitysim/wiki/Phase-6a-Scope-of-Work)
    - SEMCOG coordination plan
    - Getting Jeff Newman engaged
  - How to support folks beyond the PMC

## 5b Task 2 Strategic Planning ([milestone](https://github.com/ActivitySim/activitysim/milestone/24))
  - Any comments on the [updated version of the plan](https://docs.google.com/document/d/1Q_oOsAfX1MsGc6W5oGoF7wE2twvthA6_M__NALqBtjE/edit?usp=sharing)
  - I still need to add the optional test system paragraph and development roadmap

## 5b Task 10 Support for Three Zone Systems and TVPB ([milestone](https://github.com/ActivitySim/activitysim/milestone/28))
  - Jeff adding filtering of unavailable path segments so the systems doesn't waste time evaluating complete utilities for paths that are not possible
    - no maz to tap > max distance
    - no tap tp tap with IVT == 0 
    - no further away taps if they don't serve new lines
  - Moving specification of constants out of TVPB and into yaml to save creation of lots of columns (i.e. memory)
  - Jeff has example just about running

