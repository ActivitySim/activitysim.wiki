# Agenda
* Phase 8 Scopes of Work
* Phase 7 release

# Meeting Notes
## Phase 8 Scopes of Work
* Proposed Phase 8 Scope are almost ready to be disseminated to bench consultants. Most of the proposed tasks are pretty straightforward (copy/pasted from consultant’s proposals) but there are a few changes. Some tasks are slightly different than proposed, such as cherry-picking a subset of things proposed by consultants. They also added tasks so that all consultants have a place to participate in the roadmap task.
* Joe would like the consultants to review the documents and provide feedback, such as: Does this scope language look right? Along the lines of what you proposed? Are the budgets appropriate?


## Phase 7 Release Progress (Scoped Tasks)
A Phase 7 release is not available yet due to the issues related to disaggregate accessibilities. Once these are resolved, a Phase 7 release can be made.

Scoped tasks are enumerated tasks that should be completed as part of Phase 7.
- 🟢 Sharrow [#611](https://github.com/ActivitySim/activitysim/pull/611) **merged**
- 🟡 School Escorting [#574](https://github.com/ActivitySim/activitysim/pull/574)
  - CS has made minor changes for consistency/interoperability with sharrow.
  - **Pending final OK from RSG to merge**.
- 🔴 Disaggregate Accessibility [#614](https://github.com/ActivitySim/activitysim/pull/614) 
  - Upon merge with develop branch (which now includes recent shadow pricing changes) there are unexplained inconsistencies in results:
    - Work location accessibility changes significantly when shadow pricing is enabled vs disabled.
    - When shadow pricing is enabled, work location accessibility has small but unexpected variance when computed with multi-process vs single-process.
  - RSG is currently looking into this issue.
- 🟢 Shadow Pricing [#613](https://github.com/ActivitySim/activitysim/pull/613) **merged**

