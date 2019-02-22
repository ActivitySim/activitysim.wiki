## Verification
  - Updated shadow pricing scatterplots below, which show it is not quite working correctly
  - Started working on OD-pair worker and student flow scatterplots, but spot checking a few origins showed that the results looks bad, so switched to individual tracing of expression values for the trace household
  - As noted in this new [table](Verification#verification-progress), destination choice has two significant clean-ups, which will change the shadow pricing results.  Plan to fix and then re-run and re-generate plots.  
  - Now tracking verification progress in this [table](Verification#verification-progress), which includes the list of code and expression clean-up todos
  - @Ben to continue working through verification/tracing, @Jeff to work on clean-up todos
  - Plan to work through all sub models, clean-up/fix, and then produce aggregate summaries comparing tm1 results to asim

## Outreach
  - SFCTA and PSRC have started discussing planning for the Apps conference workshop
  - @Bhargava to get familiar with the setup and run the example
  - Ohio DOT planning to join in summer 2020 for Toledo (to go along with SEMCOG)
  - Oregon DOT / Metro quite interested in joining, possibly this year
  - [AMPO Planning & Tools Symposium](http://www.ampo.org/news-events/2019-ampo-planning-tools-training-symposium/)  (Minneapolis, MN – May 7 -9) submission?
  - I'll share some outreach related to linking ActivitySim with [matsim](https://www.matsim.org/) for a complete open source cloud-based model system 
  - We should update the [Governance](Governance) page with the revised contract management and funding plan
  - @Bill talk with MWCOG and MAG

## Shadow pricing by iteration scatter plots 
  - c=ct-ramp multiplicative method, d=daysim additive method
  - ![gradeschool_c_sch_.gif](images/spscatter/gradeschool_c_sch_.gif)
  - ![gradeschool_d_sch_.gif](images/spscatter/gradeschool_d_sch_.gif)
  - ![highschool_c_sch_.gif](images/spscatter/highschool_c_sch_.gif)
  - ![highschool_d_sch_.gif](images/spscatter/highschool_d_sch_.gif)
  - ![university_c_sch_.gif](images/spscatter/university_c_sch_.gif)
  - ![university_d_sch_.gif](images/spscatter/university_d_sch_.gif)
  - ![work_low_c_wrk_.gif](images/spscatter/work_low_c_wrk_.gif)
  - ![work_low_d_wrk_.gif](images/spscatter/work_low_d_wrk_.gif)
  - ![work_med_c_wrk_.gif](images/spscatter/work_med_c_wrk_.gif)
  - ![work_med_d_wrk_.gif](images/spscatter/work_med_d_wrk_.gif)
  - ![work_high_c_wrk_.gif](images/spscatter/work_high_c_wrk_.gif)
  - ![work_high_d_wrk_.gif](images/spscatter/work_high_d_wrk_.gif)
  - ![work_veryhigh_c_wrk_.gif](images/spscatter/work_veryhigh_c_wrk_.gif)
  - ![work_veryhigh_d_wrk_.gif](images/spscatter/work_veryhigh_d_wrk_.gif)