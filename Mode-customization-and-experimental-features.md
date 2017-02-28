The [[RESOLVE modes]] can easily be customized, so that interested users can write their own modes with completely adapted sets of parameters and combinations of algorithm blocks.

The subdirectory "configuration" holds all the needed information for resolve to run any customized mode saved there. The basic concept of defining a mode resides on two type of simple text files: "runfiles" (ending .run) and "parameter configuration files" (ending .cfg), saved in the respective directories in "configuration". 

A **runfile** specifies which algorithm is being used in what order and using which set of parameters. The algorithms are defined in "algorithm.py" and comprise different optimization tasks that can be combined in different ways. The syntax is that first a loop number indicates how often the following algorithm blocks are repeated and then the algorithms with their parameter files are listed. A simple example would be

> 10

> resolve_map resolve.cfg

> resolve_pspec resolve.cfg

which would run ten times the extended sources MAP optimization followed by a power spectrum parameter inference using the parameter set specified in resolve.cfg. 

All possible algorithms are listed [here](#list-of-algorithms), at the end of this page.

##List of algorithms

