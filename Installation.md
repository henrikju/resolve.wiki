## Installation procedure

RESOLVE in its current state is mostly a python package, with some parts written in cython for better performance. The installation of the main package is therefore quite straight forward, as long as all prerequisite libraries are installed ([Prerequisite libraries](## Prerequisite libraries)). Just download or clone the code package master branch from the github repository. 

The code is mostly ready to go. Only if the approximative response, introduced in the fastresolve paper (http://adsabs.harvard.edu/cgi-bin/nph-data_query?bibcode=2016arXiv160504317G&db_key=PRE&link_type=ABSTRACT), should be used a quick cython compilation needs to be run. For this, go to the subdirectory "response_approximation" and run once 
python setup.py install (--inplace).

## Prerequisite libraries
- the full python package: numpy, scipy, pyfits, matplotlib, cython
- the statistical inference package [nifty](https://github.com/information-field-theory/nifty)
- the general Fourier transform package [gfft](https://github.com/mrbell/nifty)
- the radio astronomical data reduction package CASA for meausrement set support.
- optional: the python-casacore module for direct import of measurement sets. 
- optional: the radio imager wsclean for optional use of its gridding routines.
- optional: the astropy package for astronomical coordinate system support in numpy images. 