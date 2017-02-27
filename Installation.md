## Installation procedure

RESOLVE in its current state is mostly a python package, with some parts written in cython for better performance. The installation is therefore quite straight forward.  After all prerequisite libraries are installed ([[Prerequisite libraries]]), 
## Prerequisite libraries
- the full python package: numpy, scipy, pyfits, matplotlib, cython
- the statistical inference package [nifty](https://github.com/information-field-theory/nifty)
- the general Fourier transform package [gfft](https://github.com/mrbell/nifty)
- the radio astronomical data reduction package CASA for meausrement set support.
- optional: the python-casacore module for direct import of measurement sets. 
- optional: the radio imager wsclean for optional use of its gridding routines.
- optional: the astropy package for astronomical coordinate system support in numpy images. 