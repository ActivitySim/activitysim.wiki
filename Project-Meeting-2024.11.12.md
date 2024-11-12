# Agenda
* Phase 10A Technical Scoping

# Admin
* Phase 10A
   * Aiming for consensus process for tackling performance issues between bench contractors
      * Technical team comes with proposal for issues to tackle and which firms would work on which issue
   * Compatibility with Pandas x2
      * Jeff is using Phase 9 funds to figure out why it is slow and figure out what the problem is
      * Do not need to write a task about this
   * Feature 
   * Skim variables input checker
      * Jeff can solve this problem easily
      * Level of effort = 2 days
   * Validate all input files for all components before running anything
      * Solved by data model; but using data model is 1-3 years away
      * Level of effort = 2 weeks to do an intermediary fix
      * Should be a less than 1 minute check of inputs; Means it should not include running data through it
      * Limit it to syntax;  First two check boxes and not third in description
      * Should be tested
      * Penciling in CS to do
   * Input checker enhancements #894
      * Closed task
   * Preprocessors and Annotators available for every model #895
      * Level of effort = 2 weeks
      * First step = full audit of which one is missing components
      * 2 weeks will not cover doing it for every model
      * Second step = unit test 
      * Deliverable is code that functionally works and is unit tested but not fully tested with all model components turned on
      * RSG (David H) to write-up what would be the deliverable and penciled in to lead the task 
   * Multi-year Development Roadmap #745
      * Roadmap should incorporate things about governance
      * Integrate first Roadmap with Consortium developed document
      * Pencil in WSP to lead Task
      * Level of effort = TBD?  Maybe 2 weeks, but seems high
      * Create one pdf (point in time) & wiki (living document) that is "The Roadmap" that incorporates or points to all other documents
        * Wiki can be done in Github that tracks version releases
      * Pencil in WSP to lead Task
   * PopulationSim dependency update
      * Design question:  When you install ActivitySim, should PopulationSim be installed as well?  
      * Level of effort = 2 weeks
      * Pencil in RSG to lead task 
   * Next Steps: Write up scopes and budget for assigned tasks and deliver to Joe;  Use template from previous scopes