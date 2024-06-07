# Agenda
* Phase 9a update

# Action Items
* Create a matrix-like list of runs that provide results, listed by the different specs 
  * [Latest Run Results](https://camsys.sharepoint.com/:x:/r/sites/ActivitySim/Shared%20Documents/General/Phase%209a/RunMatrix_PerformanceResults.xlsx?d=w03a959f8910a40e7aa95ca408cc525d4&csf=1&web=1&e=diOkwr)
* Runs to do
  * RSG
    * Rerunning the explicit chunking tests, keeping the environment variables consistent between the two
  * WSP
    * 
# Meeting Notes
* [Full Scale Performance: Single Process, Sharrow On, Explicit Chunking](https://github.com/ActivitySim/sandag-abm3-example/issues/19)
  * Explicit chunking for 4 models (ones with higher memory usage), with chunking set to 0.5 (2 chunks)
  * Trip destination did not have much memory usage reduction, which could be a bug. Other models tested had 30-50% reduction in RAM.
  * There are changes in RAM usage for components where there wasn’t explicit chunking. There was also a difference between the two runs where the environment variables were not consistent, which could explain that difference. They are doing another run to make sure everything is the same.
  * There could also be a sharrow memory release difference between the two runs.
  * Note that there are only differences in the impacts of environment variables are changed when sharrow is on or multiprocess is on.
  * There’s are a few very, thin memory spikes. It would be interesting to see any differences if there were more chunks.
* [Full Scale Performance: Single Process, Sharrow On](https://github.com/ActivitySim/sandag-abm3-example/issues/6)
