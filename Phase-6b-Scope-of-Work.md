### Table of Contents
  - [Task 1: Project Management](#task-1-project-management)  
  - [Task 2: Vehicle Type Model](#task-2-vehicle-type-model)  
  - [Task 3: Software Development Tools](#task-3-software-development-tools)  
  - [Task 4: Visualizer](#task-4-visualizer)  

### Task 1: Project Management
...

**Deliverable(s):**
- ...

[top](#table-of-contents)

### Task 2: Vehicle Type Model
...

**Deliverable(s):**
- ...

[top](#table-of-contents)

### Task 3: Software Development Tools
Consultant will propose and implement a prototype systematic multi-platform performance benchmarking approach. The performance benchmarking approach will explicitly support:
* Testing across multiple machines, including documentation of machine configurations such as RAM, CPU, operating system, and other relevant attributes.
* Testing across different versions of ActivitySim, including integration with ActivitySim’s public commit history on GitHub in order run compatible benchmarks for older or intermediate versions of the code, to help identify what code changes triggered particular shifts in benchmark performance.

Prototype benchmarks will be developed using a subset of existing Travis tests for the current version of ActivitySim, and it is expected that these benchmarks will not be compatible with ActivitySim code from prior to the current release. In addition to replicating Travis tests, the benchmarking approach to be adopted is planned to be able to support performance benchmarking of any reproducible test, including performance of individual components and submodels, but developing specific benchmarks for individual components or submodels is left for a future task and is not included in this scope of work.

Consultant will enhance the system for distribution and installation of future ActivitySim releases, in consultation with the ActivitySim Project Management Committee and other ActivitySim contributors. Consultant will migrate the default ActivitySim installation to use the conda-forge package repository. Consultant will ensure that every ActivitySim dependency (both required and optional) is already available in conda-forge, or submit to conda-forge any repositories not currently in that system (e.g. openmatrix). Consultant will provide assistance to the ActivitySim Project Management Committee with respect to making any additional ActivitySim releases, but will not be the party primarily responsible for managing ActivitySim releases. Other than ensuring compatibility with conda-forge, responsibility for managing general ActivitySim releases is not included in this task.

Consultant will submit a pull request to remove the “orca.py” file from the ActivitySim repository’s master branch, and edit all other files in the repository to use “orca.py” as a regular library dependency from conda-forge, instead of the previously integrated version of that file.

**Deliverables:** 
  - Email and online support to contributor and agency user and pull requests
  - Updated source code as necessary
  - Updated documentation as necessary
  - Implementation of a prototype benchmarking suite, and support for agency user installations and benchmark runs.
  - Updated ActivitySim distribution system
  - Pull request to remove “orca.py” from ActivitySim

[top](#table-of-contents)

### Task 4: Visualizer
...

[top](#table-of-contents)

**Deliverable(s):**
- ...

[top](#table-of-contents)