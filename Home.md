#ActivitySim  
ActivitySim is an open platform for activity-based travel modeling. It emerged from a consortium of Metropolitan Planning Organizations (MPOs) and other transportation planning agencies that wanted to build a shared, open, platform that could be easily adapted to their individual needs, but would share a robust, efficient, and well-maintained common core.

ActivitySim is being built on the same methodology and software stack that [UrbanSim](https://github.com/UDST/Urbansim) is based on, and will initially have dependencies on UrbanSim, but these may eventually be eliminated by refactoring UrbanSim and creating a common core that both UrbanSim and ActivitySim depend on.


## Work Completed
Phase I of platform development was completed in the summer of 2015.  An evaluation of work completed in Phase 1 of ActivitySim development can be found in the [[Phase 1 Evaluation]].

Core capabilities established in Phase I of ActivitySim development include:

**Data Handling**  
ActivitySim operates on two data formats, [HDF5](https://www.hdfgroup.org/HDF5/) and [Open Matrix (OMX)](https://github.com/osPlanning/omx).  The HDF5 format is used for managing flat files, including land use inputs, synthetic population files, and accessibility files.  The OMX format is used for managing network skims.  Two key data structures in ActivitySim are pandas.DataFrame and pandas.Series. [ORCA](https://github.com/UDST/orca) is an orchestration/pipeline tool that defines dynamic data sources and connects them to processing functions.  
  
**Utility Expression Calculator (UEC) and Configurations**  
ActivitySim has a UEC configuration system in place.  ActivitySim reads in UECs as Pandas DataFrame or Series. There are 3 UEC configuration variations:
- simple choice model UEC
- destination choice model UEC (which combines the destination choice UEC and destination choice alternatives files)
- complex choice model UEC (comprised of 3 files: a csv based UEC with description, a csv based coefficient file and a YAML setting file)  
  
**Expression Evaluation**  
ActivitySim has an expression evaluation system in place.  ActivitySim provides two ways to evaluate expressions.  Simple expressions are evaluated using DataFrame.eval().  Python expressions, denoted by beginning with the @ character, are evaluated in the context using custom Python's eval() function.  
  
**Utility Computation**  
Utilities are computed using pandas.DataFrame matrix multiplication function dot().  
  
**Logit Choice Engines**  
The only logit choice engine implemented in ActivitySim is the multi-nomial logit.  Implementation of N-level nested logit capabilities are an important goal of Phase II platform development.  
  
**Activity Simulations**  
The simulation of model components are executed as steps registered with ORCA. 
  
**Model Component Implementations**  
Ten out of 29 SANDAG CT-RAMP sub-models are implemented.  Two of the 10 implemented models are complete; the other 8 models are partially complete.  Although only 10 models are implemented in ActivitySim, some of these models can be transferred to other similar models without significant effort.  These transferable models are grouped by:  
- tour destination choices
- tour TOD choices, and
- tour mode choices.