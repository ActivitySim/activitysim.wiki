## Agenda
* Estimation enhancement (David H/Jeff)
* Dependency lock update (Sijia)
* Admin update (Joe)
* ActivitySim at MoMo'25

## Technical
### Estimation enhancement
* Estimation mode was slow and cumbersome, needed to rerun ActivitySim multiple times
* Task 1 Estimation Runtime Performance
* Task 2 Estimation Usability Improvements
* Run Multiprocessing in estimation mode, can change format of estimation data bundles (EDB)
* Built into the CI test to ensure EDB consistency -- new format
* Allows for destination choice alt sampling in estimation mode (not previously allowed), includes chosen alt.; 1-zone and 2-zone (TAZ+MAZ) versions
* Changed data frame to ID-CASE, ID-ALT format (preferred for LARCH)
* EDB size drastically reduced
* Tested on Prototype MTC model with synthetic data
  * convert from CSV to Parquet format made huge improvements in read/write time, output size
* Tested on SANDAG model with real data
  * took advantage of LARCH functionality, e.g., modify specs in LARCH without going into ActivitySim; LARCH "doctor" data cleaning utility
* Jeff added LARCH enhancements for prediction and troubleshooting functionality
* ActivitySim Users Guide updated for Estimation Mode.


