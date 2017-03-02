# RESOLVE - A Bayesian algorithm for aperture synthesis imaging in radio astronomy

[What is Resolve?](#what-is-resolve)

[Which new features does RESOLVE introduce into radio imaging?](#which-new-features-does-RESOLVE-introduce-into-radio-imaging)

[How to use Resolve?](#how-to-use-resolve)

[Tipps, tricks and limitations with the current code](#limitations-and-problems-with-the-current-code)

[Some detailed comments on Bayesian inference in imaging](#some-detailed-comments-on-bayesian-inference-in-imaging)

[Future prospects](#future-prospects)

## What is RESOLVE?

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