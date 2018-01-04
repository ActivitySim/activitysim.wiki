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
  - Discuss improvements to the repository administration:
    - We're getting significant interest from additional potential partners
    - The related [PopulationSim](https://github.com/RSGInc/populationsim), [benefits calculator](https://github.com/RSGInc/bca4abm), and buffering tool (@stefancoe) packages are all close to done
    - So, to continue to formalize the ActivitySim effort, I think we should:
      - Adopt [github.com/activitysim](https://github.com/activitysim) as our official home, similar to [visioneval](https://github.com/visioneval), [tlumip](https://github.com/tlumip), [astropy](https://github.com/astropy), etc. and make the PMC members the organization owners
      - Transfer UDST/activitysim to activitysim/activitysim (the old site will redirect)
      - Redirect ActivitySim.org to github.com/activitysim
      - Create a very lightweight website for the project that is hosted on GitHub.  See VisionEval's [site](http://visioneval.org) and [source repo](https://github.com/VisionEval/visioneval.github.io) for example.
      - Add a page describing affiliated packages, much like astropy [does](http://www.astropy.org/affiliated/index.html), with links to popsim, bca, etc. JC: Making clear that these are not yet formally part of the activitysim project/governance, though long term vision to unite all these projects/packages.
      - Update the Governance document as needed
      - This should only take a couple days of effort and we can share costs
  - Discuss our response to agencies interested in joining the effort, especially:
    - what should be included in a scope for an activitysim ABM model development RFP
    - schedule / timing
    - etc.
