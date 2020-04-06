## Task 1 Project Management ([milestone](https://github.com/ActivitySim/activitysim/milestone/23))
  - Discussed draft Phase 6 scoping Google doc [here](https://docs.google.com/spreadsheets/d/1wB_8HGpmtXL9vvysYdEItYyVMvw73r9FuRH3P-_bfEo/edit?usp=sharing)
  - Comments due in two weeks, 4/17
  - Plan to begin to prioritize in second half of April
  - Make sure we get this process into the strategic development plan

## Task 2 Strategic Planning ([milestone](https://github.com/ActivitySim/activitysim/milestone/24))
  - Discuss strategic development and contribution plan outline [here](https://docs.google.com/document/d/1EJp4QSi4kbSXnxwmJYGV2NWCm4dfP5RSbE5vkDioD94/edit?usp=sharing)
  - Comments due in two weeks, 4/17

## Task 4 I/O Improvements ([milestone](https://github.com/ActivitySim/activitysim/milestone/19))
  - No updates

## Task 5 TNCs ([milestone](https://github.com/ActivitySim/activitysim/milestone/20))
  - Summarized updated TNC example from MTC
  - Updated ActivitySim expressions
  - Need to run full sample and compare
  - Use the verification summaries from last time

## Task 6 Model Developer Tutorial ([milestone](https://github.com/ActivitySim/activitysim/milestone/21))
  - No updates

## Task 9 Estimation Mode ([milestone](https://github.com/ActivitySim/activitysim/milestone/27))
  - Discussed progress to date:
     - New estimation.yaml config file and estimation example being built
     - Each sub model gets an override choice inputs table with either HHs, persons, tour, or trips and a choice column override
     - Lots of work done to clean-up expressions so coefficients are separate from data
     - Working with sanitized data as opposed to an actual household travel survey so we don't use resources cleaning specific survey data
     - Software is quite agnostic with respect to data fields so functionality is flexible
     - User will input a household, person, tour, trip table and activitysim can also output the same thing (it currently outputs this + additional intermediate data fields as well)
     - Estimation data bundle (EDB) built for auto ownership, work location, tour mode choice
     - EDB includes coefficient file, model specification file, data values combined file (chooser data and alternatives data), and choices file
     - Working through all submodel now and restructuring inputs + adding estimation integration code
     - [Python estimation tools reviewed](Estimation-Tools-Review) and going forward with larch
  - Next steps
     - Jeff continue to work though code, Ben to work on estimation integration scripts
     - About 2/3 of task budget spent
     - How much bad data, error checking will be included?  Do we toss bad records?  For now plan is to have more articulate logging around input data issues.  Let's get through the functionality revisions and then work on input data checking (as budget allows).  Input data QA/QC is also on the phase 6 wish list since this need generally applies to all of activitysim, not just estimation integration.
     