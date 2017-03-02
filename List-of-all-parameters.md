

### Name: Type; Default; *Short Description*

**multifrequency**: boolean; False; *sets the flag whether to run in (highly experimental) multifrequency mode or not.*

**pointresolve**: boolean; False; *sets the flag whether to run in Point-resolve mode.*

**pspec**: boolean; True; *sets the flag whether to run with power spectrum reconstruction or not.*

**uncertainty**: boolean; False; *sets the flag whether to prepare to calculate an uncertainty map or not (computationally very expansive).*

**stokes**: string; I; *sets whether to run a total intensity or polarization reconstruction. Until now the polarization reconstruction is not implemented but being worked on.*

**ftmode**: string; gfft; *sets the mode which gridding library is used. Momentarily, options are: "gfft", "wsclean" (if installed).*



**fastresolve**: boolean; False; *sets the flag whether to run with the fastRESOLVE gridding approximation.*

**crude_Hessian**: boolean; False; *sets the flag whether to strongly approximate the Posterior for the power spectrum reconstruction. Only tested in conjunction with fastresolve=True.* 


**rho0**: float; 1; *a parameter that sets an overall scale for the reconstucted field during the reconstruction. Sometimes useful to tame the numerics since the lognormal field can become very large in some cases. Usually should be kept at 1.*

**pbeam**: string; ' '; *gives a directory for a primary beam file to be included in the reconstruction. The file needs to be in .npy format and have the same size as the image. No varying primary beam can be considered in the moment.*

**noise_est**: string; SNR_assumed; _**crucial parameter**_ *, sets the way RESOLVE should handle the visibility noise. An accurate knowledge of the measurement noise per visibility data point is absolutely crucial for RESOLVE to produce high quality reconstructions. The measurement noise is a central part of the statistical model behind the inference procedures implemented in RESOLVE (this would be true for any Bayesian method or even any Maximum-Likelihood-Fit of the visibility data). Options are* 

- *"SNR_assumed": Assumes an empirical signal-to-noise ratio, defined in the float parameter SNR_assumed, and calculates a constant noise level from that.* _**Standard choice.**_

- *"simple": Estimates the measurement noise from the fluctuations in the visibilities. Very inaccurate.*

- *"from_file": Loads a noise array from a file given directly in the code, resolve.py, line 1084. Rarely used.*

- *else: Uses the "sigma" column of the measurement set.*

**SNR_assumed**: float; 10; *defines the assumed signal-to-noise ratio possibly used in noise_est.*

**freq**: integer; 0 0; *Sets the spectral window and channel used for this RESOLVE run. Standard RESOLVE always works on a single channel. Averages must be produced on the measurement set level. This parameter is ignored when multifrequency=True.*

**final_convlevel**: integer; 4; *Sets the level of achieved convergences for the overall algorithm to stop before all iterations are done.*

**map_conv**: float; 1e-1; *Sets the level of difference between two extended MAP image reconstructions needed to achieve one level of convergence.*

**map_conv_u**: float; 1e-1; *Sets the level of difference between two compact MAP image reconstructions needed to achieve one level of convergence.*

**map_conv_a**: float; 1e-1; *Sets the level of difference between two MAP spectral index image reconstructions needed to achieve one level of convergence.*

**pspec_conv**: float; 1e-1; *Sets the level of difference between two power spectrum reconstructions needed to achieve one level of convergence.*

**pspec_conv_a**: float; 1e-1 *Sets the level of difference between two spectral index power spectrum reconstructions needed to achieve one level of convergence.*

**map_algo**: string; L-BFGS-B; _**crucial parameter**_, *sets which oprimization routine is used to find the MAP solution for the extended field.* _**Standard is L-BFGS-B**_ *. Options are either "sd" for a steepest descent or any of the routines implemented in scipy.optimize.minimize (https://docs.scipy.org/doc/scipy-0.18.1/reference/generated/scipy.optimize.minimize.html).*

**map_algo_u**: string; L-BFGS-B; _**crucial parameter**_, *sets which oprimization routine is used to find the MAP solution for the compact field.* _**Standard is L-BFGS-B**_ *. Options are either "sd" for a steepest descent or any of the routines implemented in scipy.optimize.minimize (https://docs.scipy.org/doc/scipy-0.18.1/reference/generated/scipy.optimize.minimize.html).*

**map_algo_a**: string; L-BFGS-B; _**crucial parameter**_, *sets which oprimization routine is used to find the MAP solution for the spectral index field.* _**Standard is L-BFGS-B**_ *. Options are either "sd" for a steepest descent or any of the routines implemented in scipy.optimize.minimize (https://docs.scipy.org/doc/scipy-0.18.1/reference/generated/scipy.optimize.minimize.html).*

**pspec_algo**: string; cg; _**crucial parameter**_, *sets which oprimization routine is used to find the solution for the power spectrum.* _**Standard is cg**_ *. Options are either "cg" for conjugate gradient or "sd" for a steepest descent, both from nifty.*
 
**pspec_algo_a**: string; cg; _**crucial parameter**_, *sets which oprimization routine is used to find the solution for the spectral index power spectrum.* _**Standard is cg**_ *. Options are either "cg" for conjugate gradient or "sd" for a steepest descent, both from nifty.*

**callbackfrequency**: integer; 5; *sets the frequency with which intermediate iterations of optimization routines are saved. Can be found in "last_iterations".*

**uvcut**: string; False; *Sets whether to apply a uvcut to the data. Options are:*

- *"smaller": only keep visibilities at uv distances smaller than uvcutval.*

- *"larger": only keep visibilities at uv distances larger than uvcutval.*

- *"False": no uvcut. *

**uvcutval**: float; 1000; *the uv distance cutoff in numbers of wavelengths used in uvcut.*


**init_type_m**: string; const; _**crucial parameter**_, *which extended starting guess to use for the first MAP optimization. Options are:*

- *"const": a constant value. Works well if the constant value is chosen from a known total source flux (see [[Home]]).*

- *"dirty": uses the dirty image. From experience, not adviced in most cases. 

- *else: assumes the string parameter to point to a file that is assumed to be a .npy-file holding an image as starting guess (e.g. a CLEAN image). *

**init_type_u**: string; const; _**crucial parameter**_, *which compact starting guess to use for the first MAP optimization. Options are:*

- *"const": a constant value. Works well if the constant value is chosen from a known total source flux (see [[Home]]).*

- *"dirty": uses the dirty image. From experience, not adviced in most cases. 

- *else: assumes the string parameter to point to a file that is assumed to be a .npy-file holding an image as starting guess (e.g. a CLEAN image). *

**init_type_a**: string; _**crucial parameter**_, *which extended starting guess to use for the first MAP optimization. Options are:*

- *"const": a constant value. Works well if the constant value is chosen from a known total source flux (see [[Home]]).*

- *else: assumes the string parameter to point to a file that is assumed to be a .npy-file holding an image as starting guess (e.g. a CLEAN image). *

**init_type_p**: string; structure; _**crucial parameter**_, *which power spectrum starting guess to use for the first MAP optimization. Options are:*

- *"const": a constant value. Simple but ok if chosen rather high and if the image starting guess is not bad.*

- *"k^2": a generic falling power law with index 2.*

- *"k^2_mon": a generic falling power law with index 2, with specially adjusted monopole roughly estimated from the starting guess.

- *"structure": a generic falling power law with index 2, with specially adjusted scale roughly estimated from the starting guess.

- *else: assumes the string parameter to point to a file that is assumed to be a .npy-file holding a specific power spectrum as starting guess (e.g. from a CLEAN image). *

**init_type_p_a**: string; structure; _**crucial parameter**_, *which power spectrum starting guess to use for the first MAP optimization. Options are:*

- *"const": a constant value. Simple but ok if chosen rather high and if the image starting guess is not bad.*

- *"k^2": a generic falling power law with index 2.*

- *"k^2_mon": a generic falling power law with index 2, with specially adjusted monopole roughly estimated from the starting guess.

- *"structure": a generic falling power law with index 2, with specially adjusted scale roughly estimated from the starting guess.

- *else: assumes the string parameter to point to a file that is assumed to be a .npy-file holding a specific power spectrum as starting guess (e.g. from a CLEAN image). *

**highmonopole**: boolean; True; *sets that, in addition to any power spectrum starting guess, the monopole is set to a very high value. From many tests, this ensures some numerical stability and prevents the optimization routine to run into a zero solution, at the cost of a somewhat longer runtime to bring down the monopole.*

**highmonopole_a**: boolean; False; *sets that, in addition to any spectral index power spectrum starting guess, the monopole is set to a very high value. From many tests, this ensures some numerical stability and prevents the optimization routine to run into a zero solution, at the cost of a somewhat longer runtime to bring down the monopole.*

**sg_logim**: boolean; False; *Needs to be set to "True" if an extended starting guess image is in effect the logarithm of that image. Sometimes needed if only the log of the log-normal model image was saved.* 

**sg_meanim**: boolean; False; *Needs to be set to "True" if an extended starting guess image is in effect the logarithm of that image* _**and**_ only its mean should be used. Sometimes needed if only the log of the log-normal model image was saved.*

**sg_logim_u**: boolean; False; *Needs to be set to "True" if a compact starting guess image is in effect the logarithm of that image. Sometimes needed if only the log of the log-normal model image was saved.* 

**sg_meanim_u**: boolean; False; *Needs to be set to "True" if a compact starting guess image is in effect the logarithm of that image* _**and**_ only its mean should be used. Sometimes needed if only the log of the log-normal model image was saved.*

**sg_meanim_a**: boolean; False; *Needs to be set to "True" if only the mean should be used from a spectral index starting guess image.*

**m_start**: float; -6; *start value for a constant extended starting guess. This is especially effective if the value is roughly the logarithm of the total flux divided by the number of pixels (see [[Home]]).*

**u_start**: float; -2; *start value for a constant compact starting guess. This is especially effective if the value is roughly the logarithm of the total flux divided by the number of pixels (see [[Home]]).*

**a_start**: float; -2; *start value for a constant spectral index starting guess.*

**p_start**: float; 0.1; *start value for a constant power spectrum starting guess.*

**p_start_a**: float; 0.1; *start value for a constant spectral index power spectrum starting guess.*

**zoomfactor**: float; 1; Sets of factor the scale up or down a starting guess image if the number of pixels do no coincide with the chosen imsize settings. An interpolation routine from scipy is employed ([[https://docs.scipy.org/doc/scipy-0.15.1/reference/generated/scipy.ndimage.interpolation.zoom.html]]).*



**M0_start**: float; 0; *An almost deprecated test parameter, that enforces numerical stability of the conjugate gradient routine for the matrix inversion needed in the power spectrum parameter estimation. It adds a positive constant diagonal to the matrix to ensure positive definiteness. The value is gradually reduced as not needed any more for this. This was needed in older versions, but the current setting seems stable enough, thus, usually set to zero.*

**M0_start_a**: float; 0; *An almost deprecated test parameter, that enforces numerical stability of the conjugate gradient routine for the matrix inversion needed in the spectral index power spectrum parameter estimation. It adds a positive constant diagonal to the matrix to ensure positive definiteness. The value is gradually reduced as not needed any more for this. This was needed in older versions, but the current setting seems stable enough, thus, usually set to zero.*

**bins**: float; 70; *The power spectrum is effectively binned for the parameter estimation and this parameter sets the nimber of (logarithmic) bins.*

**bins_a**: float; 70; *The spectral index power spectrum is effectively binned for the parameter estimation and this parameter sets the nimber of (logarithmic) bins.*

**beta**: float; 1.5; _**crucial parameter**_ *, one of two major hyperprior parameters of the point-resolve Posterior. Sets the slope towards high flux sources of the point source inverse gamme prior.*

**eta**: float; 4e-6; _**crucial parameter**_ *, one of two major hyperprior parameters of the point-resolve Posterior. Sets the cutoff at the lower flux sources end of the point source inverse gamme prior.*

**alpha_prior**: float; 0; *A hyper-prior parameter of the power spectrum inverse gamma prior. It sets a damping of different scales. Should be left at "0", which keeps the prior similar to a non-informative Jeffreys prior.*

**alpha_prior_a**: float; 0; *A hyper-prior parameter of the spectral index power spectrum inverse gamma prior. It sets a damping of different scales. Should be left at "0", which keeps the prior similar to a non-informative Jeffreys prior.*

**smoothing**: float; 10; *A hyper-prior parameter of the power spectrum prior. The power spectrum model encompasses a "smoothing prior" ensuring the power spectrum te be sufficiently smooth (as expected from physical processes). This factor sets the basic smoothing scale. The larger, the stronger the smoothing.*

**smoothing_a**: float; 10; *A hyper-prior parameter of the spectral index power spectrum prior. The power spectrum model encompasses a "smoothing prior" ensuring the power spectrum te be sufficiently smooth (as expected from physical processes). This factor sets the basic smoothing scale. The larger, the stronger the smoothing.*


**map_alpha**: float; 1e-4; *Numerical paramter, setting the canonical step length of the used extended optimization method.*

**map_tol**: float; 1e-5; *Numerical paramter, setting the wanted accuracy for convergence of the used extended optimization method.*

**map_clevel**: float; 3; *Numerical paramter, setting the convergence level (times of convergence criteria met to achieve global convergence) of the nifty internal extended steepest descent method.*

**map_iter**: float; 100; *Numerical paramter, setting the maximum number of iterations used extended optimization method.*

**map_alpha_u**: float; 1e-4; *Numerical paramter, setting the canonical step length of the used compact optimization method.*

**map_tol_u**: float; 1e-5; *Numerical paramter, setting the wanted accuracy for convergence of the used compact optimization method.*

**map_clevel_u**: float; 3; *Numerical paramter, setting the convergence level (times of convergence criteria met to achieve global convergence) of the nifty internal compact steepest descent method.*

**map_iter_u**: float; 100; *Numerical paramter, setting the maximum number of iterations used compact optimization method.*

**map_alpha_a**: float; 1e-4; *Numerical paramter, setting the canonical step length of the used spectral index optimization method.*

**map_tol_a**: float; 1e-5; *Numerical paramter, setting the wanted accuracy for convergence of the used spectral index optimization method.*

**map_clevel_a**: float; 3; *Numerical paramter, setting the convergence level (times of convergence criteria met to achieve global convergence) of the nifty internal spectral index steepest descent method.*

**map_iter_a**: float; 100; *Numerical paramter, setting the maximum number of iterations used for the spectral index optimization method.*

**pspec_tol**: float; 1e-3; *Numerical paramter, setting the wanted accuracy for convergence of the used power spectrum optimization method.*

**pspec_clevel**: float; 3; *Numerical paramter, setting the convergence level (times of convergence criteria met to achieve global convergence) of the used power spectrum optimization method.*

**pspec_iter**: float; 150; *Numerical paramter, setting the maximum number of iterations used for the power sepctrum optimization method.*

**ncpu**: float; 2; *Number of cpus that can be used in multithreading of nifty processes.*

**nrun**: float; 8; *Number of random vectors that are used in estimating inverse operator matrix representations in nifty processes. For high accuracies, especially for uncertainty estimations, this should be much higher than 8, at least 128.*

**ncpu_a**: float; 2; *Number of cpus that can be used in multithreading of nifty processes for all calculations concerning the spectral index.*

**nrun_a**: float; 8; *Number of random vectors that are used in estimating inverse operator matrix representations in nifty processes for all calculations concerning the spectral index. For high accuracies, especially for uncertainty estimations, this should be much higher than 8, at least 128.*

**reg_var**: float; 0.9; *Numerical parameter guiding the update of the measurement noise variance vector if updated using the noise_estimation algorithm. The lower, the more of the newly estimated value is trusted and directly used.*



**simulating**: boolean; False; * Sets whether to run in simulation mode.*

**compact**: boolean; False *Sets whether to also simulate compact sources from an inverse-gamma-like distribution, roughly matching the prior assumptions in Point-Resolve.*

**k0**: float; 19099; *If the extended field is simulated as a log-normal field, this sets the breaking point of the assumed broken power spectrum describing the covariance of the underlying Gaussian random field.*

**sigalpha**: float; 2.0; *If the extended field is simulated as a log-normal field, this sets the slope of the assumed broken power spectrum describing the covariance of the underlying Gaussian random field.*

**signal_seed**: integer; 454810740; *If the extended field is simulated as a log-normal field, this sets the signal_seed of the underlying Gaussian random field.*

**p0_sim**: float; 9.7e-18; *If the extended field is simulated as a log-normal field, this sets the constant values assumed to be multiplied with a broken power spectrum describing the covariance of the underlying Gaussian random field.*

**offset**: float; 0; *If the extended field is simulated as a log-normal field, this sets the offset of the underlying Gaussian random field mean away from zero.*3

**compact_seed **: integer; 36327868; *If the compactfield is simulated, this sets the signal_seed of the underlying inverse-gamma distribution draws.*

**sim_eta**: float; 1e-7; *If the compactfield is simulated, this sets the main parameter of the underlying inverse-gamma distribution.*

**SNR**: float; 1; *Sets the wanted signal-to-noise-ratio of the simulation.*

**noise_seed**: integer; 3127312; *Sets the noise seed of the simulation.*

**noise_corruption**: float; 0.; *Sets a factor by which the assumed noise variance is corrupted with respect to the real noise variance of the simulation.*
