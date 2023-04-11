# Agenda

- Road Map Update
- Discussion questions

  - _Do we want to continue to develop/maintain 3-zone model code?_
    If no participating agency is planning on using this formulation, 
    we should consider ending support for it ASAP to allow that time to be spent supporting other more useful things.

  - _Is validation testing against TM2 results at scale a thing we want to do?_
    The BayDAG PR included a number of component level tests that are backed by comparisons 
    against TM2 results at scale.  The datasets for these tests are large and it is unclear whether they can be supported in the CI package.
