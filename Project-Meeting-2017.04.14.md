## Pipelining and random numbers
  - Discuss progress from [last meeting](Project-Meeting-2017.03.31)
  - Coding complete and full model runs successfully [#88](https://github.com/UDST/activitysim/issues/88)
  - @RSG - update documentation since this is a significant revision to the framework

## Separating defaults (mtctm1) from the core
  - We began prototyping a better separation of concerns, as discussed in Elizabeth's review and also a bit [here](https://github.com/UDST/activitysim/wiki/Project-Meeting-2017.03.16) and [#169](https://github.com/UDST/activitysim/issues/88)
  - We suggest two repos, in part to help with testing, and also with integration with other projects like the popSim and bca4abm projects   

    Question/Comment from E: I am in support of "separate repos for separate things" in general.  If we fast-
    forward to how most agencies are going to use it, they will have their own folder of "models" which they will 
    probably put under version control and we will want to view the changes to those models separately from 
    changes to ActivitySim itself.  However, I think it is still useful to have a working model "packaged" with 
    activitysim.  It doesn't have to be called "default", it could be called "base" or "examples" or something 
    else.  I'm not sure how this helps with testing?  
  - @RSG - discuss proposed plan (which is related to the governance plan discussion) before we do much more work

## Governance / management
  - Updated the [Development](https://udst.github.io/activitysim/development.html) page to better describe our existing technical governance / management 
  - @Joe - discuss updates to governance plan
