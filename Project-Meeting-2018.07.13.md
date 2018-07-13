## Trip mode choice
  - coding complete, see pull request [#243](https://github.com/ActivitySim/activitysim/pull/243)
  - currently fixing a few remaining expression issues in trip mode choice for the full scale run using our great tracing and debugging data pipelining tools 
  - overall model runtimes at around XXX hours single threaded

## Documentation / release
  - in the process of updating the documentation 
  - plan to release soon

## Phase 4 scope of work
  - updated [scope of work](Phase-4-Scope-of-Work) based on ITM discussion
  - we are still hopefully on track for a September 1 NTP
  - group decided to go with ARC and SANDAG as the two additional regions for this scope of work, why?
    - ARC is similar to MTC TM1 so effort is easiest
    - SANDAG has time to support effort, we can use the multiple zone pilot project data, and we're going to use it to test two zone system support  
    - we'll need to figure out how to go from SANDAG's three zone systems to two zone systems
    - we'll probably add to the maz input data, a best stop area by transit (line-haul mode | skim set) and use that for building transit paths.  Basically a simpler, more DaySim style transit virtual path builder.
  - @Ben to revise scope of work 