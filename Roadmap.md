# Roadmap for Implementation

This page contains high-level tasks or Milestones (referred to as 'epics' in some project tracking systems), for the implementation of ActivitySim.  It is intended to be collaboratively created and edited by the partners in this project.

We will use GitHub issues and tasks to reference to these Milestones, and Git pull requests will also link to these.  This approach enables ongoing tracking of the project from its high-level objectives, to the specific tasks that need to be completed to achieve them, to the commits that resolve them.

## Milestones
Below are the Milestones for the implementation phase of this project, which will subsequently be fleshed out to include a list of issues/tasks to complete each one:

1. Extend UrbanSim data types to include skims, trips, tours, transit paths
1. Extend UrbanSim model types to include N-level Nested Logit
1. Extend UrbanSim model types to include within-household interactions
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