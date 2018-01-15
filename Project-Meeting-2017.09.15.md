## At-work subtours
  - Completed [plan](At-Work-Subtour-Models) for implementation
  - Cleaned-up/revised some of the model step names, including expression files, logging/tracing, and user documentation
    - mandatory_scheduling --> mandatory_tour_scheduling
    - destination_choice  --> non_mandatory_tour_destination_choice
    - non_mandatory_scheduling  --> non_mandatory_tour_scheduling
  - Also improved the getting started guide with more details, linking, better organization, etc.
  - Merged cleaned-up version to master and posted new package to pypi
  - Working on adding [arguments](https://github.com/activitysim/activitysim/issues/198) to the pipeline model steps to make reuse of model components easier, for example
    - 'location_sample', TYPE='non_mandatory_tour',
    - 'location_sample, TYPE='atwork_subtour',
  - After that, start on person time window management
  - Will need to update the person time window table after running the earlier models since it's an input to the at-work models

## Testing
  - During clean-up, we realized we broke [testing on Windows](https://github.com/activitysim/activitysim/issues/197).  It works on Travis and Mac
  - It is broken for @Stefan as well on Windows; @Jeff looking into it on his Windows box

## Berkeley meeting prep
  - The meeting agenda is as follows:
    - Project goals
    - Status updates
    - Schedules
    - Key staff / participants
    - Inter-project coordination
  - Joe will share the [[Governance]] info and I'll share the [[Roadmap | Home#project-progress--roadmap]]
  - We should put together some procedures for reviewing contributions and providing feedback
  - The VisionEval [contributor review process](https://github.com/gregorbj/VisionEval/wiki/Contribution-Review-Criteria) is a good starting point
  - @Joe, with help from others, will work on an ActivitySim version
  - We can pilot our review process with Stefan's buffering contribution

