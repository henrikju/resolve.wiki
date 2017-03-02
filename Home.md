# RESOLVE - A Bayesian algorithm for aperture synthesis imaging in radio astronomy

[What is RESOLVE?](#what-is-resolve)

[Which new features does RESOLVE introduce into radio imaging?](#which-new-features-does-RESOLVE-introduce-into-radio-imaging)

[How to use RESOLVE?](#how-to-use-resolve)

[Tipps, tricks and limitations with the current code](#limitations-and-problems-with-the-current-code)

[Some detailed comments on Bayesian inference in imaging](#some-detailed-comments-on-bayesian-inference-in-imaging)

[Future prospects](#future-prospects)

## What is RESOLVE?

RESOLVE is a software package incorporating a number of Bayesian inference routines and algorithms specially designed for imaging in radio interferometry. The original RESOLVE algorithm as presented in http://adsabs.harvard.edu/abs/2016A%26A...586A..76J comprises the core part of the package. The RESOLVE package approaches imaging as a problem of statistical inference. Instead of fitting a parameter model or employing a more empirically designed (albeit very successful) algorithm like CLEAN, RESOLVE assumes a statistical model in which all image pixels become free parameters that are optimized using a Maximum-A-Posteriori (MAP) approach. In case of an extended source, the pixels are assumed to be correlated and the correlation structure is simultaneosly reconstructed and used to refine the MAP reconstruction. This means that RESOLVE constitutes an approximative inference approach, which avoids to use costly sampling procedures ([for more details see here or look into the papers](#some-detailed-comments-on-bayesian-inference-in-imaging)).



### Stable features:

- parameter-free Bayesian image reconstruction of radio continuum data with a focus on extended and weak diffuse sources.
- approximate posterior uncertainty map for the image dependent on the reconstructed image and on estimated measurement noise.
- estimation of the spatial correlation structure of the radio astronomical source.
- fastResolve module which speeds up the computation heavy standard algorithm using a gridded likelihood function with minimized information loss.
- support for measurement sets.
- included simple radio interferometric simulation tool (if uv-coverage is provided).

### Experimental (less tested) features:

- PointResolve module, allowing for the simultaneous imaging and separation of point and extended sources. 
- rough noise estimation routine, additional inferring the visibility noise variance; 
possibly more robust in high noise cases, against outliers or wrongly measured noise
- usage of wsclean(LINK) functions for performance and functionality can be activated. Mostly gridding routines and w-stacking. Wsclean needs to be installed.

### Highly Experimental (only really tested in simulations):

- Multi-frequency RESOLVE, allowing for simultaneous reconstruction of total intensity and spectral index.

## Which new features does RESOLVE introduce into radio imaging?

## How to use RESOLVE?

## Tipps, tricks and limitations with the current code

## Some detailed comments on Bayesian inference in imaging

## Future prospects