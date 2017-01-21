- Current ActivitySim ``skims`` object will become a ``NetworkLOS`` object

- Will read in the required data, for example:
    - TAZ to TAZ skims
    - TAP to TAP skims
    - MAZ to MAZ table
    - MAZ to TAP table
    - MAZ table
    - TAP table
    - TAZ table

- Will revise the expressions interface so instead of simply ``skims``, which gets a vector of TAZ OD pair data, we'll have something like:
    - ``NetworkLOS.get("OTAZ","DTAZ","TIME")`` - vector of TAZ OD pair data
    - ``NetworkLOS.get("OMAZ","DMAZ","DISTANCE")`` - vector of MAZ OD pair data
    - ``NetworkLOS.get("OMAZ","BTAP","DISTANCE")`` - vector of MAZ to boarding TAPs data
    - ``NetworkLOS.get_best_transit_path("OMAZ","DMAZ","CHEAP")`` - vector of MAZ OD pair best transit paths
    - etc.