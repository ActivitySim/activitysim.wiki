## Agenda

- Clint Daniels will provide an update on ARC model implementation
  - Showed comparisons between 4 different runs of the ActivitySim ARC implementation
  - model runtimes are significantly improved with proper chunking 
  - time of day grouping can decrease tour scheduling times
- WSP has created some code to insert tables into the ActivitySim pipeline to start models with without having to run upstream components
  - could be useful for comparison to analogous CT-RAMP models and estimation mode
- [Visualization product document](https://docs.google.com/document/d/18MCr2m48b6n_bMaxKeicBQ7HQ_3AZ_4QkhAG6fqBavc/edit)
  - Discussed creation of a data dictionary for common outputs
  - There is a data_dict.txt ActivitySim output file that does specify where the output columns are first created, but this doesn't specify everything
  - example abm data dictionaries for [ARC](https://cdn.atlantaregional.org/wp-content/uploads/abm-data-dictionary-2017.pdf) and [ODOT](https://github.com/RSGInc/SOABM/wiki/Model-Outputs#individual-trips-file---indivtripdata_iterationcsv)
  - Issue created [#523](https://github.com/ActivitySim/activitysim/issues/528)
- Next week's meetings on Nov 23 and Nov 25 are cancelled due to Thanksgiving holiday