## Agenda
* Input File Validation Update (Andrew Kay)
* Telecommute Design (Sijia Wang)
## Technical
### Input File Validation Update 
* Progress Update:
  * Additional configurations to Settings Checker
  * Update core Settings to toggle Settings Checker on and off 
  * Ability to check multiple spec/coefficient files in checker (e.g. School Escort model)
  * Introduce SettingsCheckError
  * Allow attempting to load SPEC files from Annotators and Preprocessors defined at top level
  * Set up evaluation for segmented coefficients using omnibus spec (PTYPE)
  * Set up evaluation for templated coefficients
  * Created pattern for including settings to check from Extensions modules in SANDAG example
  * Improved logging
  * Opened PR from Fork
* Things for the future:
  * Trouble with some specific model components (need to revisit to integrate into the checker)
    * trip_scheduling_choice:  The default YAML file (trip_scheduling_choice.yaml) is missing
    * trip_scheduling: The required trip_scheduling_coefficients file is missing
  * Pydantic should be handling issues related to handling "missing" if NONE is returned (what fields are required), not for validation checker
* David H will review the PR
### Telecommute Design
* 
