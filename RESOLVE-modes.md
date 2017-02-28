RESOLVE is still a relatively new algorithm package. Therefore, only a few "standard cases" have been found already that work more or less robustly. In principle, the code has a large number of possible [[numerical parameters|List of all parameters]] which can be tuned in different ways. Many of these parameters either set different run modes and have no further influence on the actualy numerics or mainly govern different numerical approaches, accuracy and precision, or convergence criteria. In theory the algorithm should converge to a correct solution as long as any of these settings are robust enough against numerical errors and mainly give a tradeoff between reconstruction quality and speed. Of course, in practice, for many of the more complex approaches in the RESOLVE package (Point-RESOLVE, MF-RESOLVE), this still is somewhat experimental and customizing the parameter settings to specific cases will be needed often.

The RESOLVE modes are different run modes that have been found to be (more or less) robust, employing a fixed set of default numerical parameters for the underlying inference and optimization routines. The idea is that for these
'standard cases' and assuming a high signal-to-noise ratio in the data, the end user only has to choose from these and doesn't need to bother with the complex numerical details. 

In addition, every interested user can [[define custom modes|Mode customization and experimental features]] and change virtually all parameters and combinations of sub-routines. This way the more experimental features like some versions of Point-Resolve or MF-Resolve or any hybrid mode can be fully explored.

## Current standard modes

- 'resolve': standard extended sources prior only. Full gridding and many changes between
 visibility and image space. In principle accurate but very slow. Bright point sorces will cause a problem and
 possibly be smoothed out.

- 'resolve_fast': standard extended sources prior only. Uses the fastresolve approximation to speed up
computation time (up to a few 100 times faster) while losing some reconstrcution quality. Bright point sorces will cause a problem and
 possibly be smoothed out.

- 'pointresolve':  extended and compact sources priors. Full gridding and many changes between
 visibility and image space. In principle accurate but very slow. In theory and proven in simulations, the algorithm can simultaneously handle compact and extended sources. Because of the complexity of the pointresolve algorithm this is nevertheless a rather experimental feature and there is a good chance that the mode needs to be customized for a given data set. 

- 'pointresolve_fast':  extended and compact sources priors. Uses the fastresolve approximation to speed up
computation time (up to a few 100 times faster) while losing some reconstrcution quality. In theory and proven in simulations, the algorithm can simultaneously handle compact and extended sources. Because of the complexity of the pointresolve algorithm this is nevertheless a rather experimental feature and there is a good chance that the mode needs to be customized for a given data set. 

- 'pure-pointresolve': a special mode that only runs with the compact prior. It would be optimal on fields consiting of purely compact sources and is, run alone, related to a simple sparsity algorithm with a pure compact dictionary, or, simple variants of CLEAN. It is useful in producing a starting guess for the compact field. 

- 'standard_resolve': runs first fastRESOLVE to obtain a good starting guess for a follow up, more accurate RESOLVE 
reconstruction. Conceptionally similar to classical major-minor cycles in CLEAN imaging. In addition this mode calculates a low-quality uncertainty image for first inspection. **Should be the "standard blind" choice**.

- 'standard_pointresolve': the same as standard_resolve, only for the pointresolve algorithm. **This is also considered a "standard blind" choice**, but with a cautionary note. Because of the complexity of the pointresolve algorithm this is nevertheless a rather experimental feature and there is a good chance that the mode needs to be customized for a given data set. 

- '_uncertainty': calculate an approximate posterior uncertainty for a given reconstructed image for the given RESOLVE mode specified befor "_", an example would be "resolve_uncertainty". This is a stand-alone uncertainty calculation. Last image needs to be specified by hand in

- '_simulation': run the chosen RESOLVE mode while simulating a data set. This mode needs a given uv-coverage to work.