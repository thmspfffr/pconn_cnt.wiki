# PREPROCESSING PIPELINE FOR COUNT DATA
## note: during "count", participants viewed a structure-from-motion type stimulus, which, in the perception of the observer, spontaneously changes its rotation direction (e.g. from backwards rotation to forward rotation). participants are asked to count the number of perceived changes in rotation direction and report the total count at the end of the run.

**(1) pconn_preproc_read_data.m**

reads in data, identifies data sets where number of triggers (be it stimulus related or button presses) is low

**(2) pconn_preproc_artvec.m**

identifies artifactual segments in data, saves time stamps

**(3) pconn_preproc_proc.m**

filters data in low- and high-frequencies, rejects artifactual components, resamples

**(4) pconn_preproc_ica.m**

computes fastica (128 low components, 32 high components) 

**(5) pconn_viewcomp_compute_vars.m**

computes variables that will later speed up visualization of components

**(6) pconn_viewcomp_v2.m**

visualizes components and provides interface for rejection of artifactual components

**(7) pconn_reject.m**

here artifactual components are being rejected

**(8) HERE's ANOTHER SCRIPT.m**

this script deals with the fact that the last 10 participants have the signals added earlier
