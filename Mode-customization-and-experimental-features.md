The [[RESOLVE modes]] can easily be customized, so that interested users can write their own modes with completely adapted sets of parameters and combinations of algorithm blocks.

The subdirectory "configuration" holds all the needed information for resolve to run any customized mode saved there. The basic concept of defining a mode resides on two type of simple text files: "runfiles" (ending .run) and "parameter configuration files" (ending .cfg), saved in the respective directories in "configuration". 

A **runfile** specifies which algorithm is being used in what order and using which set of parameters. The algorithms are defined in "algorithm.py" and comprise different optimization tasks that can be combined in different ways. The syntax is that first a loop number indicates how often the following algorithm blocks are repeated and then the algorithms with their parameter files are listed. A simple example would be "resolve.run":

> 10

> resolve_map resolve.cfg

> resolve_pspec resolve.cfg

which would run ten times the extended sources MAP optimization followed by a power spectrum parameter inference using the parameter set specified in resolve.cfg. All possible algorithms are listed [here](#list-of-algorithms), at the end of this page.

A **parameter file** is actually a file indicating all parameter changes relative to the default parameter set saved in "configuration/parameters/default-parameters.cfg" that should be used for a specific algorithm call. This way, only the parameters that should be changed need to be specified. Together with the runfile, in principle, numerous, elaborate numerical strategies of algorithm sets with different settings can be explored and combined. The syntax is that every line specifies a parameter change, which is given as "parameter type - parameter name - parameter value". An example would be "resolve.cfg":

> float ncpu 2

> float nrun 8

> string noise_est SNR_assumed

> float SNR_assumed 10

> boolean crude_Hessian False

> boolean fastresolve False

> boolean highmonopole True

> float map_alpha 1e-2

> float map_tol 1e-4

> float map_conv 7

> string map_algo L-BFGS-B

> float map_iter 200

> string init_type_m const

> float m_start -6

> string init_type_p structure

> boolean pspec True

> string ftmode gfft

> float pspec_iter 150

> integer callbackfrequency 10

To run a custom mode, a runfile needs to be saved in "configuration/runfiles" possible using any parameter file available in "configuration/parameters" as specified in the runfile itself. Then, RESOLVE can be run using the new mode in the usualy way. Say, for the runfile "custom.run", this would mean

python resolve.py _data_pathname imsize cellsize_ _**custom**_


##List of algorithms

- resolve_map

- point_resolve_map_m

- point_resolve_map_u

- point_resolve_pure_point

- mf_resolve_map_alpha

- wienerfilter_map

- resolve_pspec

- mf_resolve_pspec_a

- uncertainty_m

- uncertainty_a

- noise_estimation