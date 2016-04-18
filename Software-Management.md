In developing this software platform, we strive to adhere to a best practices approach to scientific computing, as summarized in [this article.](http://www.plosbiology.org/article/info%3Adoi%2F10.1371%2Fjournal.pbio.1001745)

# Testing Framework

A presentation on the testing infrastructure was created during a GoToMeeting presentation on June 20, and is available [here.](https://www.dropbox.com/s/xwexner9gbf4pbj/AMPO%206-20-14%2C%2011.14%20AM.mov)

The testing environment has been implemented and demonstrated using the UrbanSim repository on GitHub.  We are proposing to use the same implementation for the travel model. For reference, the links below provide the implemented testing and unit test coverage infrastructure:

* [py.test](http://pytest.org/latest/)
* [UrbanSim example using this testing approach](https://github.com/synthicity/urbansim/blob/43b095c9fe1aca4573fa8c109a7c4d78a5474daa/urbansim/models/tests/test_hedonic.py)
* [Run by Travis-CI on every push to GitHub](https://travis-ci.org/synthicity/urbansim)
* [Test coverage tracked at coveralls.io](https://coveralls.io/r/synthicity/urbansim)
* [Example project using similar testing framework](http://docs.astropy.org/en/stable/development/testguide.html)

## The Git Repo

[Where the code lives](https://github.com/synthicity/activitysim)

Working with Git and GitHub
* [GitHub’s Help](https://help.github.com/)
* [GitHub Guides](https://guides.github.com/)
* [Workflows](https://guides.github.com/introduction/flow/)
* [Example workflow from another project](http://docs.astropy.org/en/stable/development/workflow/index.html)

## Style Guides and Documentation
Python Style Guide
* [PEP8](http://legacy.python.org/dev/peps/pep-0008/)
* [Enforced by](http://pep8.readthedocs.org/en/latest/)
* [Example from Astropy](http://docs.astropy.org/en/stable/development/codeguide.html#coding-style-conventions)

Python Documentation
* [Follow the NumPy style](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt)
* [Can be compiled to HTML/PDF using Sphinx](http://sphinx-doc.org/)
* [e.g. for UrbanSim](https://github.com/synthicity/urbansim/blob/43b095c9fe1aca4573fa8c109a7c4d78a5474daa/urbansim/models/hedonic.py#L9)

## Getting Started

More information on getting started with ActivitySim's testing and development tools is available on our [website](http://udst.github.io/activitysim/development.html).