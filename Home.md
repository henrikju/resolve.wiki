# RESOLVE - A Bayesian algorithm for aperture synthesis imaging in radio astronomy

[What is RESOLVE?](#what-is-resolve)

[Which new features does RESOLVE introduce into radio imaging?](#which-new-features-does-RESOLVE-introduce-into-radio-imaging)

[How to use RESOLVE?](#how-to-use-resolve)

[Tipps, tricks and limitations with the current code](#limitations-and-problems-with-the-current-code)

[Details of the Bayesian inference approach in RESOLVE](#details-of-the-bayesian-inference-approach-in-RESOLVE)

[Future prospects](#future-prospects)

## What is RESOLVE?

RESOLVE is a software package incorporating a number of Bayesian inference routines and algorithms specially designed for imaging in radio interferometry. The original RESOLVE algorithm as presented in [the main RESOLVE paper](http://adsabs.harvard.edu/abs/2016A%26A...586A..76J) comprises the core part of the package. The RESOLVE package approaches imaging as a problem of statistical inference. Instead of fitting a parameter model or employing a more empirically designed (albeit very successful) algorithm like CLEAN, RESOLVE assumes a statistical model in which all image pixels become free parameters that are optimized using a Maximum-A-Posteriori (MAP) approach. In case of an extended source, the pixels are assumed to be correlated and the correlation structure is simultaneosly reconstructed and used to refine the MAP reconstruction. This means that RESOLVE constitutes an approximative inference approach, which avoids to use costly sampling procedures ([for more details see here](#some-detailed-comments-on-bayesian-inference-in-imaging) or [look into the papers](http://adsabs.harvard.edu/cgi-bin/nph-abs_connect?db_key=AST&db_key=PRE&qform=AST&arxiv_sel=astro-ph&arxiv_sel=cond-mat&arxiv_sel=cs&arxiv_sel=gr-qc&arxiv_sel=hep-ex&arxiv_sel=hep-lat&arxiv_sel=hep-ph&arxiv_sel=hep-th&arxiv_sel=math&arxiv_sel=math-ph&arxiv_sel=nlin&arxiv_sel=nucl-ex&arxiv_sel=nucl-th&arxiv_sel=physics&arxiv_sel=quant-ph&arxiv_sel=q-bio&sim_query=YES&ned_query=YES&adsobj_query=YES&aut_logic=OR&obj_logic=OR&author=%5Ejunklewitz&object=&start_mon=&start_year=&end_mon=&end_year=&ttl_logic=OR&title=&txt_logic=OR&text=&nr_to_return=200&start_nr=1&jou_pick=ALL&ref_stems=&data_and=ALL&group_and=ALL&start_entry_day=&start_entry_mon=&start_entry_year=&end_entry_day=&end_entry_mon=&end_entry_year=&min_score=&sort=SCORE&data_type=SHORT&aut_syn=YES&ttl_syn=YES&txt_syn=YES&aut_wt=1.0&obj_wt=1.0&ttl_wt=0.3&txt_wt=3.0&aut_wgt=YES&obj_wgt=YES&ttl_wgt=YES&txt_wgt=YES&ttl_sco=YES&txt_sco=YES&version=1)).

## Which new features does RESOLVE introduce into radio imaging?

### Stable features:

- parameter-free Bayesian image reconstruction of radio continuum data with a focus on extended and weak diffuse sources. The extended sources are statistically described via a lognormal model. [See here for details.](#details-of-the-bayesian-inference-approach-in-RESOLVE)
- approximate posterior uncertainty map for the image dependent on the reconstructed image and on estimated measurement noise.
- estimation of the spatial correlation structure of the radio astronomical source. The correlation structure of the source is represented as the covariance of the lognormal model, which is reconstructed assuming a Jeffrey's prior for the parameters of a parametrized power spectrum. [See here for details.](#details-of-the-bayesian-inference-approach-in-RESOLVE)
- fastResolve module which speeds up the computation heavy standard algorithm using a gridded likelihood function with minimized information loss.
- support for measurement sets.
- included simple radio interferometric simulation tool (if uv-coverage is provided).

### Experimental (less tested) features:

- PointResolve module, allowing for the simultaneous imaging and separation of point and extended sources. The statistical model is extended by a compact field described via a cutoff-inverse-gamma model. This model has two hyper-priors (cutoff and slope of the inverse gamma distribution) which do potentially effect the reconstruction. [See here for details.](#details-of-the-bayesian-inference-approach-in-RESOLVE)
- rough noise estimation routine, additional inferring the visibility noise variance; 
possibly more robust in high noise cases, against outliers or wrongly measured noise


### Highly Experimental (only really tested in simulations):

- Multi-frequency RESOLVE, allowing for simultaneous reconstruction of total intensity and spectral index. The statistical model is extended by a spectral index field described via a Gaussian model. This field has its own spatial correlation, which gets reconstrcuted via a similar algorithm as for the extended field. [See here for details.](#details-of-the-bayesian-inference-approach-in-RESOLVE)

- usage of [wsclean](https://sourceforge.net/projects/wsclean/) functions for performance and functionality can be activated. Mostly gridding routines and w-stacking. Wsclean needs to be installed and the pywsclean.py file needs to be put into the same directory as RESOLVE.

## How to use RESOLVE?

RESOLVE is a python package with much functionality actually being deferred to underlying C routines. For the end user it is simply started as a command line python tool using the main function resolve.py:

python resolve.py *data_pathname imsize cellsize resolve mode*

### Options:

-s "save-string": custom save directory suffix. All results with be saved in the directory "resolve_output_save-string".

-p: use python-casacore module for direct read-in of measurement sets (as opposed to the "casatools" procedure indicated below).

-v integer: verbosity, range 1 (only headers) to 5 (diagnostic outputs); default:2.

### Arguments:

*data_pathname* 

Path to the visibility data.

It is possible to directly read in measurement sets using the python-casacore module with the "-p" flag. The *data pathname* points to the measurememt set.

Since this assumes a full installation of casacore and python-casacore, there is a fall-back alternative. For this RESOLVE assumes the data to be present in a specific numpy-save (.npy) format. Measurement Sets can be read into this format with a supplied routine 'read_data_from_CASA' in the casa_tools package module which needs to be called from the CASA prompt. To do this, the following steps need to be taken:
1) Start CASA from the casatools directory and type 'import resolve_casa_functions'.
2) From the imported python module start the function 'read_data_withCASA',
e.g. as resolve_casa_functions.read_data_withCASA(<ms-filename>, save=<data directory where to read the RESOLVE-numpy format to>)
[the full function call with all keyword arguments is
read_data_withCASA(ms, viscol="DATA", noisecol='SIGMA',mode='tot', noise_est = False, save=None)]
In the end *data pathname* will be the directory that holds the numpy-save data.

If the wsclean functions are used, this needs to be again the pathname of the measurement set and no further procedure, neither with CASA nor casacore is needed.

(A more generalized interface for RESOLVE to measurement sets might get developed at some point.)

*imsize* 

Size of image in numbers of pixels of one axis. Choose as in standard CLEAN imaging.

*cellsize* 

Size of one pixel in rad. Choose as in standard CLEAN imaging.

*resolve_mode* 

Activates one of the available [[RESOLVE modes]], employing different features of the package with sets of 
(more or less) robust default parameters for the underlying inference and optimization routines. The idea is that for
'standard cases' and high SNR, the end user only has to choose from these and doesn't need to bother with the complex
numerical details. Every interested user can define [custom modes](Mode customization and experimental features) and change virtually all [parameters](#important-parameters) and combinations of sub-routines. This way the more experimental features like PointResolve or MF-Resolve can also be explored.


_**For almost all modes, the best strategy to run RESOLVE successful in a blind fashion, is to choose a **_

Current default modes:

- 'resolve': standard extended sources prior only. Full gridding and many changes between
 visibility and image space. In principle accurate but very slow. Bright point sorces will cause a problem and
 possibly be smoothed out

- 'resolve_fast': standard extended sources prior only. Uses the fastresolve approximation to speed up
computation time (uo to a few 100 times faster). Bright point sorces will cause a problem and
 possibly be smoothed out.

- 'standard_resolve': runs first fastresolve to obtain a good starting guess for a follow up, more accurate Resolve 
reconstruction. Conceptionally similar to classical major-minor cycles in CLEAN imaging. Should be the "standard blind" choice.

- '*_uncertainty': calculate an approximate posterior uncertainty for a given reconstructed image for the given setup in '*'. Stand-alone uncertainty calculation. Last image needs to be specified by hand in

- '*_simulation': run the chosen RESOLVE mode while simulating a data set. This mode needs a given uv-coverage to work.

### Important parameters:

Internal parameters for the RESOLVE code are set in parameter files, save in the folder "configuration". The parameter files are automatically loaded, depending on which of the [[RESOLVE modes]] are used. In principle, for the standard modes, most parameters can be used at default settings. Often this is not sufficient and, in addition, some of the parameters need be set by hand before each run in any case to ensure best performance. 

A list of all parameters can be found [here](List of all parameters). Parameters can simply be changed in the parameter file, which belongs to the wanted RESOLVE mode. In the following, the most important parameter decisons **neded for basically all runs of RESOLVE** are listed:

**noise_est**: string; SNR_assumed; * sets the way RESOLVE should handle the visibility noise. An accurate knowledge of the measurement noise per visibility data point is absolutely crucial for RESOLVE to produce high quality reconstructions. The measurement noise is a central part of the statistical model behind the inference procedures implemented in RESOLVE (this would be true for any Bayesian method or even any Maximum-Likelihood-Fit of the visibility data). Options are* 

- *"SNR_assumed": Assumes an empirical signal-to-noise ratio, defined in the float parameter SNR_assumed, and calculates a constant noise level from that.* _**Standard choice.**_

- *"simple": Estimates the measurement noise from the fluctuations in the visibilities. Very inaccurate.*

- *"from_file": Loads a noise array from a file given directly in the code, resolve.py, line 1084. Rarely used, therefore not implemented well.*

- *else: Uses the "sigma" column of the measurement set.*


## Tipps, tricks and limitations with the current code

This is just a list of some experiences and tipps for running RESOLVE.

- 

## Details of the Bayesian inference approach in RESOLVE

For the moment, please consult the following publications

- RESOLVE: A new algorithm for aperture synthesis imaging of extended emission in radio astronomy
http://adsabs.harvard.edu/abs/2016A%26A...586A..76J

- A new approach to multifrequency synthesis in radio interferometry 
http://adsabs.harvard.edu/abs/2015A%26A...581A..59J

- fastRESOLVE: fast Bayesian imaging for aperture synthesis in radio astronomy
http://adsabs.harvard.edu/cgi-bin/nph-data_query?bibcode=2016arXiv160504317G&db_key=PRE&link_type=ABSTRACT

- NIFTY - Numerical Information Field Theory. A versatile PYTHON library for signal inference
http://adsabs.harvard.edu/cgi-bin/nph-data_query?bibcode=2013A%26A...554A..26S&db_key=AST&link_type=ABSTRACT

- Information field theory for cosmological perturbation reconstruction and nonlinear signal analysis
http://adsabs.harvard.edu/cgi-bin/nph-data_query?bibcode=2009PhRvD..80j5005E&db_key=AST&link_type=ABSTRACT&high=5508ca396122870

## Future prospects

All further development momentarily lies with the [group of Torsten Enßlin at the MPA in Garching](http://www.mpa-garching.mpg.de/109183/Information-Field-Theory). Main lines of development encompass enhancing the Bayesian inference algorithms, scaling up the code for cluster architectures, and adding polarization imaging.