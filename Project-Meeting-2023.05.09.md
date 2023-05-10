# Agenda
*  Road Map Update - Discussion: Software + Behavior (WSP)

# Meeting Notes

### Road Map Update - Discussion: Software + Behavior
* ActivitySim Level 3 / 2.0
  * Proposed big leap would be the consistency in space/time for activities, vehicles, etc. 
    * A first step towards that would be to output itineraries.
    * Vehicle allocation could be a good first step towards the big leap to test level of effort / implementation requirements. Question about the quantity of schedule conflicts that we would be proposing re-simulating (unknown at this time).
  * Path forward could be fundamental incrementalism or broader refactoring
    * Data model and LOS manager could be a good proof of concept / incremental step. Both could be stand alone things.
  * Not proposing a completely novel approach, we would want to borrow from successful implementations.
  * Support:
    * Model specification GUI / data model
    * vehicle allocation, accessibility-based sampling
  * Concerns:
    * Do we have the data to support the proposed big leap for level 3 model? In-home data is difficult to collect.
    * Would the consortium have the funds to support development and maintenance of all three levels of ActivitySim?
    * At a conceptual level, can we sketch out the level of computational requirements? Do we have the means to implement? Is there an incremental approach possible?
    * Able to handle disaggregate establishments? CMAP and Ohio have or plan to have one.
  * Questions
    * How much detail can you provide on a proposed Level 3 framework? 
    * How to interact LOS-manager efficiently with trajectories and DTAs? 
      * Trajectories record node-to-node movements instead of skimming zone-to-zone (something to replace skimming a ridiculous number of zones, especially at the MAZ level)
  * Need to make a decision to understand how to decide on Level 3? 
    * Do we just put everything on the table and see how things shake out? What’s the process? Will the roadmap provide this type of direction?
    * What are the benefits and then have a discussion. 
* ActivitySimple
  * Concerns
    * Don’t overly constrain with a max number of nodes, for example. Still needs to be customizable.
* Roadmap will set a direction but will be routinely updated and actively adjusting the course as we move along and learn new things.
