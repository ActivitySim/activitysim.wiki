# Agenda

## Discuss the Straw Man 2.0

- Codebase 
  - All new ActivitySim codebase, with no promise of backwards compatibility
  - Stateless operation - every input is explicitly passed to every component 
  - Immutable PyArrow and Xarray data structures
  - Rigorous unit testing, not just integration testing

- Curated Example Models
  - One (or very few) canonical "Generic" model (drop the "MTC" moniker) that enables feature under the sun
  - One "Intro" model that includes the minimal set of pieces that the smallest, least sophisticated ABM user could find useful
  - One maintenance model per consortium member who chooses to submit one.


## Discussion

- What is Working
  - Many agencies have already started a transition to this new codebase
  - Building a common, "rock solid" base that is well documented

- What is not Working
  - Memory usage is very high
  - Not actually that easy to implement an ActivitySim model in a new place
  - End user "usability" and ability to see what's going on inside the model
  - Chunking
  - The relationship between upstream and downstream components
  - Certain components (esp. trip location choice) are so slow

- We need an inventory of the current state of the model and where things are used

- Is this really necessary?

- This project is not just about software, it's also about forecasting: how do we / should we do it?

- Do we really have a good grasp on two-zone vs three-zone vs one-zone, and what are the costs and benefits?








