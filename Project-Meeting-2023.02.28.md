Agenda
* Removing simulation noise in ActivitySim (Jan Zill presenting)

Meeting Notes
* Presentation given on an alternative approach to addressing random terms in choice modeling
  * _Presentation to be uploaded when received_
* Key Takeaways
  * Was implemented in a new fork of ActivitySim
  * Increases run time
    * Observed run times were approximately twice as long. Numpy was used to implement and there was some multithreading in this look at run time. On a local, smaller machine, run times were 4x. The number of cores on the machine does matter for run time implications.
  * Has promising results 
