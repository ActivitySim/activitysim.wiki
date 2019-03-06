## Verification
  - Jeff fixed all the [verification table](Verification#verification-progress) issues
  - I re-traced our trace HH and confirmed the fixes
  - TM1 style shadow pricing looking much better, see plots below
  - Daysim style shadow pricing still has issues
  - Discussed Daysim approach with Mark and need to make a couple small fixes, see [#250](https://github.com/ActivitySim/activitysim/issues/250)
  - Need to update the example to use ctramp method and more efficient damping factor
  - Next steps
    - Now comparing shadow pricing results for 3 iterations
    - Need to review tour departure and duration logsum results
    - Then move on to next submodels

## Shadow pricing by iteration scatter plots 
  - c=ct-ramp multiplicative method, d=daysim additive method
  - ![gradeschool_c_sch_.gif](images/spscatter_update/gradeschool_c_sch_.gif)
  - ![gradeschool_d_sch_.gif](images/spscatter_update/gradeschool_d_sch_.gif)
  - ![highschool_c_sch_.gif](images/spscatter_update/highschool_c_sch_.gif)
  - ![highschool_d_sch_.gif](images/spscatter_update/highschool_d_sch_.gif)
  - ![university_c_sch_.gif](images/spscatter_update/university_c_sch_.gif)
  - ![university_d_sch_.gif](images/spscatter_update/university_d_sch_.gif)
  - ![work_low_c_wrk_.gif](images/spscatter_update/work_low_c_wrk_.gif)
  - ![work_low_d_wrk_.gif](images/spscatter_update/work_low_d_wrk_.gif)
  - ![work_med_c_wrk_.gif](images/spscatter_update/work_med_c_wrk_.gif)
  - ![work_med_d_wrk_.gif](images/spscatter_update/work_med_d_wrk_.gif)
  - ![work_high_c_wrk_.gif](images/spscatter_update/work_high_c_wrk_.gif)
  - ![work_high_d_wrk_.gif](images/spscatter_update/work_high_d_wrk_.gif)
  - ![work_veryhigh_c_wrk_.gif](images/spscatter_update/work_veryhigh_c_wrk_.gif)
  - ![work_veryhigh_d_wrk_.gif](images/spscatter_update/work_veryhigh_d_wrk_.gif)