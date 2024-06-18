# Agenda
* Phase 9a updates
  * [Latest Run Results](https://camsys.sharepoint.com/:x:/r/sites/ActivitySim/Shared%20Documents/General/Phase%209a/RunMatrix_PerformanceResults.xlsx?d=w03a959f8910a40e7aa95ca408cc525d4&csf=1&web=1&e=diOkwr)
* Admin

# Meeting Notes
* Latest Run Results are posted to the ActivitySim Consortium Sharepoint folder. A link to the live file is posted in the agenda (above) and in the meeting notes. Links can also be posted to Issues. CS is looking into how to add to Github.
* WSP conducted a run with the latest code from Jeff, with the np.where translation (detects and fixes), single thread, single process, with sharrow on, and the run completed in 6.9 hours, significantly less than without the np.where fix (expected to be around 38-56 hours, since there is not an apples-to-apples run for direct comparison). WSP will also run this version of the code with multiprocess.
* It's still unclear why np.where doesn't seem to have an adverse impact on runtime, when run with multiprocessing.
* Recent chunking runs need to be added to the Latest Run Results spreadsheet.
* The group meeting on Tuesday is canceled, while we wait for several model runs to be completed. Coordination will occur via email with the small group conducting the various runs.

