# Agenda
- [Sparse Sharrow](https://activitysim.github.io/sharrow/walkthrough/sparse.html) for 2-zone systems
- Technical Working Group update

# Meeting Notes
## Sparse Sharrow
* Plan was to use off-the-shelf sparse processes as much as possible, use some standard sparse libraries from python to handle some of the data mgmt, and not do custom things too much. However, some new code needed.
* [Documentation](https://activitysim.github.io/sharrow/walkthrough/sparse.html) is available within the sharrow documentation: https://activitysim.github.io/sharrow/walkthrough/sparse.html
* Process
  * Load in an xarray.dataset
  * Need a MAZ-to-TAZ mapping file
  * Attach the sparse data into the array by using the redirection toolkit and use the sparse_blender code (identical to way ActivitySim is doing it today)
  * Digitization is the offset position of the otaz and dtaz positions for the omaz and dmaz
  * Additional array is the sparse version of the skim (_s_...), generalized compressed spare array (GCXS), which also the data to be stored in an efficient way
  * Put the trips together with the skims into a DataTree
  * Setting the blending distance – anything above that is coming directly from dense skims and anything below that would be a blended mix of the two
  * Users would want to pick a blending distance that’s consistent with the sparse data.
  * Compiling includes the mapping and the blending – all that lookup math is in the compiled code.
  * This is not fully implemented with the MTC 2-zone example, yet.
## Technical subcommittee update
* First topic was to discuss approach to ActivitySim components and whether updates should be a new component or a switch.
* Not much more resolution than the larger group in making a decision but there have been some good discussions.
* They have broken things down to understand the differences between what’s best from the perspective of a developer versus a standard user.
  * Recognition that the group is mostly developers and they solicited for input/perspective from the users' side.
* Next time, the group wants to come back to the larger group with something for them to react to. 
