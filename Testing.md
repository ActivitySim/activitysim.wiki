# Testing Infrastructure

A presentation on the testing infrastructure was created during a GoToMeeting presentation on June 20, and is available [here.](https://www.dropbox.com/s/xwexner9gbf4pbj/AMPO%206-20-14%2C%2011.14%20AM.mov)

The testing environment has been implemented and demonstrated using the UrbanSim repository on GitHub.  We are proposing to use the same implementation for the travel model. For reference, the links below provide the implemented testing and unit test coverage infrastructure:

* [py.test](http://pytest.org/latest/)
* [UrbanSim example using this testing approach](https://github.com/synthicity/urbansim/blob/43b095c9fe1aca4573fa8c109a7c4d78a5474daa/urbansim/models/tests/test_hedonic.py)
* [Run by Travis-CI on every push to GitHub](https://travis-ci.org/synthicity/urbansim)
* [Test coverage tracked at coveralls.io](https://coveralls.io/r/synthicity/urbansim)
* [Example project using similar testing framework](http://docs.astropy.org/en/stable/development/testguide.html)
