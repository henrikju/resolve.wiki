*resolve_mode* 

Activates one of the available RESOLVE modes, employing different features of the package with sets of 
(more or less) robust default parameters for the underlying inference and optimization routines. The idea is that for
'standard cases' and high SNR, the end user only has to choose from these and doesn't need to bother with the complex
numerical details. Every interested user can define custom modes and change virtually all parameters and combinations 
of sub-routines. This way the more experimental features like PointResolve or MF-Resolve can also be explored.
For details see the wiki. 
Current default modes:

- 'resolve': standard extended sources prior only (link paper). Full gridding and many changes between
 visibility and image space. In principle accurate but very slow. Bright point sorces will cause a problem and
 possibly be smoothed out

- 'resolve_fast': standard extended sources prior only (link paper). Uses the fastresolve approximation to speed up
computation time (uo to a few 100 times faster). Bright point sorces will cause a problem and
 possibly be smoothed out.

- 'standard_resolve': runs first fastresolve to obtain a good starting guess for a follow up, more accurate Resolve 
reconstruction. Conceptionally similar to classical major-minor cycles in CLEAN imaging. Should be the "standard blind" choice.

- '*_uncertainty': calculate an approximate posterior uncertainty for a given reconstructed image for the given setup in '*'. Stand-alone uncertainty calculation. Last image needs to be specified by hand in

- '*_simulation': run the chosen RESOLVE mode while simulating a data set. This mode needs a given uv-coverage to work.