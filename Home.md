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

## Tipps, tricks and limitations with the current code

## Details of the Bayesian inference approach in RESOLVE

## Future prospects