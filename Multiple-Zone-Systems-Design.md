## Overview

The SANDAG CT-RAMP model has three zone systems: MAZs, TAZs, and TAPs.  The Current ActivitySim ``skims`` object supports TAZ to TAZ skims.  In order to support multiple zone systems, the ``skims`` object needs to be something more like a ``NetworkLOS`` object.

## Input Data
All input tables will be in HDF5 format and all input skim matrices in OMX format

The inputs to the ``NetworkLOS`` object are:
  - NetworkData.HDF5
    - TAZ table with a ZONE key and additional optional attributes
    - MAZ table with a ZONE key and a TAZ foreign key and additional optional attributes
    - TAP table with a ZONE key and a MAZ foreign key and additional optional attributes
    - MAZ to nearby MAZs network LOS table with (OMAZ, DMAZ, MODE) key and additional optional attributes
    - MAZ to nearby TAPs network LOS table with (OMAZ, DTAP, MODE) key and additional optional attributes

  - OMX skim matrix files
    - multiple TAZ to TAZ skim matrix files with (OTAZ, DTAZ, TIMEPERIOD) key
    - multiple TAP to TAP skim matrix files with (OTAP, DTAP, TIMEPERIOD) key

## SANDAG specific
A pre-processor script will create the NetworkData.HDF5 file by reading the various SANDAG specific files as follows:
  - bikeTazLogsum.csv - convert to TAZ to TAZ OMX skim
  - bikeMgraLogsum.csv - MAZ to MAZ table
  - walkMgraTapEquivMinutes.csv - MAZ to TAP table
  - walkMgraEquivMinutes.csv - MAZ to MAZ table
  - mgra_based_input2012.csv - MAZ table
  - Accessam.csv - convert from TAZ to TAP to MAZ to TAP table
  - Tap_ptye.csv - TAP table
  - Zone_term.csv - TAZ table
  - Zone_park.csv - TAZ table

## NetworkLOS Queries
All ``NetworkLOS`` queries are vectorized, i.e. they take vector arguments and return vectors.

The ``NetworkLOS``  query interface will be revised to support expressions such as:
  - ``NetworkLOS.get("OTAZ","DTAZ","TIME")`` - given a vector of OTAZs and a vector of DTAZs return a vector of TAZ OD pair data
  - ``NetworkLOS.get("OMAZ","DMAZ","DISTANCE")`` - given a vector of OMAZs and a vector of DMAZs return a vector of MAZ OD pair data
  - ``NetworkLOS.get("OMAZ","DTAP","DISTANCE")`` - given a vector of OMAZs and a vector of DTAPs return a vector of MAZ to TAP data
  - ``NetworkLOS.get_tap_pairs("OMAZ","DMAZ","BEST")`` - given a vector of OMAZs and a vector of DMAZs return a vector of best TAP pairs (OTAP, DTAP) data
  - @Ben - todo