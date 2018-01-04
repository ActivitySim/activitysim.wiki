## SANDAG multiple zone system prototype
  - Project completed and [final test results](https://github.com/UDST/activitysim/wiki/Revised-Multiple-Zone-Systems-Tests) posted
  - Made some additional speed-ups due to sampling improvements, as described in [#167](https://github.com/UDST/activitysim/issues/167)

## Documentation and release
  - Finished outstanding documentation updates, merged develop into master, updated issues and milestones
  - Posted a new release to [pypi](https://pypi.python.org/pypi/activitysim)
  - Updated the [Progress Report](https://github.com/UDST/activitysim/wiki/Progress-Report-Phase-3)
  - Drafted initial [Contribution Review Questions](https://github.com/UDST/activitysim/wiki/Contribution-Review) for review
  
## TRB meeting agenda
  - Discuss [work program](https://github.com/UDST/activitysim/wiki/Phase-3-Amendment-Scope-of-Work) for 1st half of 2018 
  - Discuss improvements to the administrative management of the consortium:
    - We're getting significant interest from additional potential partners
    - The related [PopulationSim](https://github.com/RSGInc/populationsim), [benefits calculator](https://github.com/RSGInc/bca4abm), and buffering tool (@stefancoe) packages are all close to done
    - A little bit of better marketing and organization would be helpful
    - So, to continue to formalize the ActivitySim effort, I think we should:
      - Adopt [github.com/activitysim](https://github.com/activitysim) as our official home, similar to [tlumip](https://github.com/tlumip), [visioneval](https://github.com/visioneval), [astropy](https://github.com/astropy), etc. and make the PMC members the organization owners
      - Transfer UDST/activitysim to activitysim/activitysim (the old site will redirect)
      - Redirect ActivitySim.org to github.com/activitysim.  I bought ActivitySim.org last weekend for $10 for the PMC.
      - Create a lightweight website for the project that links to the repos, the wiki, issues, etc. and is hosted on GitHub.  See astropy's [site](http://www.astropy.org/) and [source repo](https://github.com/astropy/astropy.github.com) for example.
      - Add a page describing affiliated packages, much like astropy [does](http://www.astropy.org/affiliated/index.html), and link to PopulationSim, the benefits calculator, and the buffering tool.  Like astropy, we can attribute the packages as stable, in-development, etc.  
      - Update the Governance document as needed
      - This will only take a couple days of effort and the costs can be shared across projects
  - Discuss our response to agencies interested in joining the effort, especially:
    - what should be included in a scope for an activitysim ABM model development RFP
    - schedule / timing
    - etc.
