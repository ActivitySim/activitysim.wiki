# Multiple Zone Systems
  - @Ben reviewed the working [design](Multiple-Zone-Systems-Design)
  - @Wu sent over all the network LOS CSV files and is still working on the OMX files
  - A GISDK script to export TransCAD matrices to OMX is [here](https://github.com/osPlanning/omx/wiki/TransCAD)
  - I will convert the SANDAG inputs to the new format and put them on [MTC's box account (https://mtcdrive.app.box.com/v/activitysim)
  - We will create a new branch in the repo for the multiple zone system testing
  - We don't plan to merge it with the master until the larger ActivitySim project funds the work, probably next year
  - We will write a little prototype orca model that reads the new inputs, starts-up a ``NetworkLOS`` object, runs a bunch of queries, and prints timing statements and what not.  
  - We will start prototyping next week