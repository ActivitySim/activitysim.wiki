When contributing to ActivitySim, the set of [questions](#review-criteria) below will be asked of the contribution.  Make sure to also review the [Development documentation](http://activitysim.github.io/activitysim/development.html) before making a submittal.  The automated test system also provides some helpful information where identified.

## Review Process
To submit a contribution for review, issue a pull request with a comment introducing your contribution.  The comment should include a brief overview, responses to the [questions](#review-criteria), and pointers to related information.  The entire submittal should ideally be self contained so any additional documentation should be in the pull request as well.  The [PMC](Governance#project-management-committee-pmc) and/or its Contractor will handle the review request, comment on each question, complete the [feedback](#feedback) form, and reply to the pull request.  If accepted, the commit(s) will be [squashed and merged](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-request-merges#squash-and-merge-your-pull-request-commits).  Its a good idea to setup a pre-submittal meeting to discuss questions and better understand expectations.

## Review Criteria
  1. Does it contain all the required elements, including a runnable example, documentation, and tests?
  2. Does it implement good methods (i.e. is it consistent with good practices in travel modeling)?
  3. Are the runtimes reasonable and does it provide documentation justifying this claim?
  4. Does it include non-Python code, such as C/C++?  If so, does it compile on any OS and are compilation instructions included?
  5. Is it licensed with the ActivitySim license that allows the code to be freely distributed and modified and includes attribution so that the ‘provenance’ of the code can be tracked? Does it include an official release of ownership from the funding agency if applicable?
  6. Does it appropriately interact with the data pipeline (i.e. it doesn't create new ways of managing data)?  
  7. Does it include regression tests to enable checking that consistent results will be returned when updates are made to the framework?
  8. Does it include sufficient test coverage and test data for existing and proposed features? 
  9. Any other comments or suggestions for improving the developer experience? 

## Feedback
The PMC and/or its Contractor will provide feedback for each review criteria above and tag each submittal category as follows:

| Status                         | Code     | Documentation	| Tests/Examples | 
|--------------------------------|----------|-------------------|----------------|
| Accept                         |          |                   |                |
| Accept but recommend revisions |          |                   |                |
| Do not accept                  |          |                   |                |
| Abstain                        |          |                   |                |
