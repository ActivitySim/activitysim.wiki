## Verification
  - See [verification](Verification) page for aggregate summaries status
  - TM1 does model mandatory travel for children too young for school.  The documentation and size terms suggest otherwise, but there are mandatory tours for preschool kids.  I plan to turn it back on to be consistent.  We probably want to add an additional school segment - preschool - to make things clearer for the next developer/user.  This is what TM2 does.  
  - I reviewed all ASIM expressions against TM1 UECs and identified three differences:
    - parking costs need to be turned
    - all zones assumed to have short walk access to transit since we decided long ago to not implement transit subzones since multiple-zones is a superior approach.  This will cause differences in the verification.  
    - free parking is not implemented, including downstream expressions 
  - @Ben currently tracing calculations for indiv non-mandatory tour freq since something isn't right
  - @Jeff to implement parking costs and free parking and other fixes as identified
  - @Ben to continue verifying / tracing

## Project admin
  - Welcome Oregon DOT to the consortium!  
  - Jeff added sampling and logsums for non-mandatory travel
  - Jeff finished implementing the atwork subtour freq expressions 
  - Cost to complete to add parking costs and free parking model is $5k (~ 20 hours of Jeff)

## Shadow pricing by iteration scatter plots 
  - ![gradeschool_c_sch_.gif](images/spscatter_verification/gradeschool_c_sch_.gif)
  - ![highschool_c_sch_.gif](images/spscatter_verification/highschool_c_sch_.gif)
  - ![university_c_sch_.gif](images/spscatter_verification/university_c_sch_.gif)
  - ![work_low_c_wrk_.gif](images/spscatter_verification/work_low_c_wrk_.gif)
  - ![work_med_c_wrk_.gif](images/spscatter_verification/work_med_c_wrk_.gif)
  - ![work_high_c_wrk_.gif](images/spscatter_verification/work_high_c_wrk_.gif)
  - ![work_veryhigh_c_wrk_.gif](images/spscatter_verification/work_veryhigh_c_wrk_.gif)
  - [Daysim style](https://github.com/ActivitySim/activitysim/wiki/DaySim-approach-shadow-pricing-by-iteration-scatter-plots) shadow pricing results look similar 