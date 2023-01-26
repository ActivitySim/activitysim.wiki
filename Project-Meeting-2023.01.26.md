# Agenda

* Phase 7 Release 
  - so so so close
    - shadow pricing MP deadlock has been resolved.
    - the code assumes, but does not actually check, that all subprocesses agree on whether shadow pricing is converged.
  - orca is problematic
    - Adding arguments to `step` functions is extremely tricky.
    - In `placeholder_sandag` 2-zone, we get `RuntimeError: table 'school_destination_size' was dropped.`
* Phase 8 Scopes of Work