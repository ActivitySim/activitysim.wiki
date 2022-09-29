# Action Items
* Joe to send out follow-up email regarding vice-chair appointment, articulate roles, and memorialize the stuff that we informally talked about (distributing tasks more broadly), and request nominations for vice-chair role
* Agencies to contact Joe if they would like to have a recorded presentation included. 
* Joe to develop a template for presentation.
* RSG to evaluate potential impacts of bug in time windows identified by Jeff and another bug related to spec file. 

# Meeting Notes
###  Governance Document Updates / Vice-Chair Appointment 
* https://github.com/ActivitySim/activitysim/wiki/Governance#pmc-chair--vice-chair
* **ACTION ITEM:** Joe to send out follow-up email regarding vice-chair appointment, articulate roles, and memorialize the stuff that we informally talked about (distributing tasks more broadly), and request nominations for vice-chair role
###  [AMPO Conference Session Planning](https://docs.google.com/document/d/1MDUPsyqn4fMTq11oNW_5qisM5OWjU-Df/edit?usp=sharing&ouid=107769452384266178514&rtpof=true&sd=true)
* The early bird date has been extended until September 23. Is there any deadline for speaker rate registration? For conference-related questions (like registration questions), contact Lesile at lreardon@ampo.org.
* Content/participation suggestion: invite RSG and WSP to be able to concisely present some technical activities completed recently but focus the panel on partners. 
* Latest panel:
  * Joe
  * Dennis
  * Someone from MWCOG
  * Maybe Guy
* Other agencies could provide content to be presented, even if they aren’t going to attend. They could record their presentation ahead of time. SANDAG would be interested in this. SEMCOG is probably closest to being able to deploy ActivitySim in production (Jilan to work with Joe on this). 
* **ACTION ITEM**: Other agencies to contact Joe if they would like to have a recorded presentation included. 
* **ACTION ITEM**: Joe to develop a template for presentation.
### Phase 7 Task Updates
* Task 2: Sharrow Part 1, 1 Zone Models - PR #542
  * Task complete
  * Code review complete
  * Jeff is responding to comments (mostly documentation related)
  * A lot of the documentation-related comments were focused on usability, not a barrier to completing the review
* Task 3: Sharrow Part 2: 2 & 3 Zone Models - PR by August 23rd
  * PR has been issued
* Task 4: Sharrow Time Windows - PR by Sept 13th
  * PR has been issued
  * Bug in time windows implementation discussed earlier
    * Confirmed that this is not a problem for the new models with new estimation (SEMCOG, MWCOG, SANDAG, and MTC)
    * Jeff to fix and close the issue if it’s not an issue in the new models
    * **ACTION ITEM**: David to see if this impacts joint tours.
  * Now, Jeff has also found another one (stemming from spec files)
  * **ACTION ITEM**: Jeff made a guess on how things are supposed to be. Joel will look into the issue to see what he did and confirm it’s correct. Jeff to send Joel a link to the issue.
* Task 5: School Pickup - PR by Aug 15th
  * Issued PR
  * Joe Flood has been reviewing the PR
  * David has fixed some consistency issues, thinks everything has been resolved.
* Task 6: Disaggregate Accessibility – PR by August 31st
  * Working in one zone model, now runs multithreaded (from 3 hours to 20 minutes)
  * Next step to implement in two zone model (sample microzones)
  * Write the merge code, to merge back with real synthetic population
  * Hoping to have PR by Sept 30th
  * Also want to do some testing to recommend a sample rate
* Task 7: Shadow Pricing - PR by Sept 30th
  * Still targeting the end of the month
  * Need to test with MTC prototype
###  Phase 8 Interim Tasks
  * [CS](https://docs.google.com/document/d/1aSO-ADmzhX_FvVf83zLdXu8aKcref3me/edit?usp=sharing&ouid=107769452384266178514&rtpof=true&sd=true)
  * [RSG](https://docs.google.com/document/d/1H9SftftDu5V5fY1qqZHxdR5wIDYhmhQb/edit?usp=sharing&ouid=107769452384266178514&rtpof=true&sd=true)
  * [WSP](https://docs.google.com/document/d/1ap4m9kLAic0DEzakWoBhQoqhQmUqWJSE/edit?usp=sharing&ouid=107769452384266178514&rtpof=true&sd=true)