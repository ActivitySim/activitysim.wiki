# Agenda

## Phase 7 Release Progress (Scoped Tasks)

Scoped tasks are enumerated tasks that should be completed as part of Phase 7.

- 🟢 Sharrow [#611](https://github.com/ActivitySim/activitysim/pull/611) **merged**

- 🟡 School Escorting [#574](https://github.com/ActivitySim/activitysim/pull/574)
  - CS has made minor changes for consistency/interoperability with sharrow.
  - **Pending final OK from RSG to merge**.

- 🔴 Disaggregate Accessibility [#614](https://github.com/ActivitySim/activitysim/pull/614) 
  - Upon merge with develop branch (which now includes recent shadow pricing changes) there are unexplained inconsistencies in results:
    - Work location accessibility changes significantly when shadow pricing is enabled vs disabled.
    - When shadow pricing is enabled, work location accessibility has small but unexpected variance when computed with multi-process vs single-process.

- 🟢 Shadow Pricing [#613](https://github.com/ActivitySim/activitysim/pull/613) **merged**

## Phase 8