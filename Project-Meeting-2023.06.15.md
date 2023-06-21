# Agenda
* Admin
  * Task status review & schedule
  * Teams Meeting Recordings
* Conferences
  * TRB Workshop Proposal
  * Discuss paper topics for TRB Annual Meeting
* Continued discussion on survey data and frequency (if there's time)

# Action Items

# Meeting Notes
* Task status review & schedule
  * Roadmap – ongoing progress
  * ORCA replacement - code review ongoing
    * WSP posted several comments and identified bugs. They are about 50% through the code but think that they are through the most important ones.
      * Unit tests are not established with and without chunking. Chunking is enabled in one test, but set to infinite, so it’s not actually utilizing chunking. Jeff needs to make some updates to make the code work with chunking.
      * Jeff will add a unit test with chunking to replicate errors and then fix them.
    * RSG is still reviewing and will post some additional comments. RSG is about 70-80% through with review.
    * Jeff suggests that there be a 6-month beta release to make sure it works for folks before it’s an “official” release.
  * Data Type
    * WSP tentatively planning to present approach on June 27, but could bump to later if ORCA review request requires more time.
  * New Data Pipeline Format - done
  * Input Checking
    * RSG has been evaluating a Pandera vs pydantic approach. Jeff, David H, and Dave O discussed yesterday, and RSG is testing some performance issues and still exploring the pros/cons of each. 
  * Documentation tasks – structure is set up but need to get ORCA replace finalized first. Templating work is about 50% done and, over the next two weeks, CS wants to get ORCA replacement to be done enough for a pull request, with 3-4 templates provided.
  * User’s Guide – not started yet
  * Memory leak check – This is a WSP T&M task, and WSP will wait until after all the higher priority/scoped work is done. They will address this topic if there are still fixes to be made and budget available.
* Teams Meeting Recordings
  * CS will be providing new calendar invites with a new meeting link. The meetings will be set within a Teams channel so that all members of the consortium have access to the recordings and can share with others, without having to request permission. CS will be trying new things with the administrative side of the meetings/notes/recordings and are requesting patience as we figure out what's best for the group.
  * As of now, the plan is to keep all of the recordings within this Teams channel and the periodically archive them in a Google Drive, to be set up by AMPO.
* Conferences
  * TRB Workshop Proposal
  * Discuss paper topics for TRB Annual Meeting
* Continued discussion on survey data and frequency (if there's time)