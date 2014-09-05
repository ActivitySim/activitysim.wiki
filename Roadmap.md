# Roadmap for Implementation

This page contains high-level tasks or Milestones (referred to as 'epics' in some project tracking systems), for the implementation of ActivitySim.  It is intended to be collaboratively created and edited by the partners in this project.

We will use GitHub issues and tasks to reference to these Milestones, and Git pull requests will also link to these.  This approach enables ongoing tracking of the project from its high-level objectives, to the specific tasks that need to be completed to achieve them, to the commits that resolve them.

## Milestones
Below are the Milestones for the implementation phase of this project, which will subsequently be fleshed out to include a list of issues/tasks to complete each one:

1. Extend UrbanSim data types to include skims, trips, tours, transit paths
1. Extend UrbanSim model types to include N-level Nested Logit
1. Extend UrbanSim model types to include intra-household interactions
1. Register every data structure to be used in ActivitySim
1. Register every model to be implemented in ActivitySim
1. Create an instance of every data structure (name, structure, elements)
1. Create an instance of every model (model structure, reference to data)
1. Create test data and unit tests for each model instance
1. Create run management process to execute all model components in model system
1. Complete a simulation run exercising all models, using test data
1. Use data from one MPO to expand model specifications to minimal configurations
1. Code all variables needed for minimal specifications
1. Test model system using minimal configuration on data from one MPO
1. Profile computational performance and prioritize performance tuning
1. Refine and generalize virtual transit path building procedures
1. Refine skim-handling procedures to optimize performance
1. Test model system using full configuration on data from one MPO
1. Write Documentation for model system API
1. Write User Documentation

## Proposed Phasing and Budget

**Phase 1** - a first version of all the relevant tasks listed above, including all data structures and models for a simple model (see sequence below) using MTC Travel Model One data.  Model system runs end to end on MTC data.  Simple model specifications, which may include fixed distributions.  Model results summaries: web maps/charts/tables.

1. Simple model sequence:
1. Automobile ownership
1. Usual work and school location (no shadow pricing, no mode choice logsums)
1. Coordinated daily activity pattern 
1. Mandatory tour generation
1. Non-mandatory tour generation (no joint tours)
1. Non-mandatory tour location choice (no mode choice logsums)
1. Mandatory tour scheduling
1. Non-mandatory tour scheduling
1. Tour mode choice
1. Trip mode choice

Schedule: 6 months for basic version and initial release.  Conda / PIP installer
Cost: $150K

**Phase 2**: add complex tours, then joint tours. Extend model validation and reporting.

Schedule: 6 months, with updated installers
Cost: $150K

**Phase 3**: Finish out model specifications for reference model (MTC), implement full calibration procedures.  

Schedule: 6 months
Cost: $150K

**Phase 4**: Refinement: performance tuning, increased testing, more complete documentation; adding features/specifications as needed; training materials; and deployment among all agency partners, including integration with various traffic assignment platforms

Schedule: 6 months
Cost: $150K

**Phase 5**: Ongoing maintenance (repeating): continual testing of all partner's models, updating of code and supporting libraries as needed, increased testing, improved documentation and tutorials, new features as prioritized

Schedule: 6 months
Cost: $25K per partner (scaling with new partners)