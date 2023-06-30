# Agenda
* Status update on input checker
* Conferences
  * Discuss paper topics for TRB Annual Meeting
* Response to Eric Miller editorial

# Meeting Notes

### Admin
* Caitlin has set up an ActivitySim Google Drive. Joe to set up permissions and such to make it easy to access development and administrative stuff.
### Input Checker Update
****Presentation: [input_checker_pt4_pydantic&pandera.pptx]**(https://github.com/ActivitySim/activitysim/files/11919500/input_checker_pt4_pydantic.pandera.pptx)
* Pandera implementation 
  * Input checker file; specify class for each input table; inherit the class; and then you can define checks, field, etc. 
  * It can integrate with the enums file, where you can specify enumerated variables that makes easy checking
  * Specify custom checks
  * Very simple to call
  * Down side – it’s not a true “data model” does not explicitly embed the relationships (you have to join files), like Pydantic does
* Pydantic
  * Explicitly embed relationships
  * Operates on “serialize” data
  * Similar to pandera but a little more overhead because of this serialize step
  * Not the most computationally efficient but it is useful for understanding and building a tool based on relationships – more useable
* Runtime for MTC is ~30 minutes with pydantic approach versus pandera which is ~30 seconds. You could do pydantic that doesn’t serialize – there may be something incorrect with the implementation to get it down to 2 to 5 minutes. RSG can look into optimizations and/or Pydantic 2.0.
* Anticipating validators on zone files and other inputs, just not presented today.
* Path forward
  * Retain and improve on Pandera approach
  * Leave Pydantic example available for those that want to use it or if we move to that in the future
### TRB
