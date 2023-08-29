# Agenda
 - Numeric Data Type Update
 - Admin
    - [Response to Miller Editorial - Final](https://docs.google.com/document/d/15do6cb8lmFzVMluB9612Tc_jEszVglNJ/edit)
    - Partners Only Meeting 8/24: Phase 9 Procurement
    - TransLink interest / guest attendance
    - ActivitySim Drive

# Action Items / Key Decisions

# Meeting Notes
* Overview of Approach
  * There are different types of options for numeric values: integer type (8, 16, 32, or 64) with signed (range of -128 to 127) or unsigned (range  of 0 to 255). 
  * For most variables, we'd be safe to use unsigned int8. However, when we do numeric operations on unsigned int8, a negative could be produced, which could default to 255. For these reasons, it was recommended to move forward without using unsigned integers.
  * For signed integers, there is numeric overflow with lower byte integer specifications. For example, there are operations that calculate a chaperone weight. Each individual variable is int8; when the weight is calculated, there’s an overflow with the calculations. The process currently does not smartly upflow the number of integer bytes that are needed. A potential solution would be to resolve these cases by manually upcast the variables as int64.


_Notes still being added_