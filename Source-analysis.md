Source analysis is done using the eLoreta spatial filtering technique. The scripts should be executed in the following order:

### (1) pconn_cnt_src_sa.m

compute forward model from individual MRI scans

### (2) pconn_cnt_src_cs.m

computes cross spectra across "all" frequencies. note that cross spectra can also be computed in later scripts.

### (3) pconn_cnt_src_compute_common_filter.m

computes a common dipole orientation by averaging the cross spectra in source space

### (4a) pconn_cnt_src_dfa.m

computes DFA/cvar/amp in source space

### (4b) pconn_cnt_src_pow.m

computes power in source space

### (5a) all_src_clusterstat.m

see ~/pconn_all/all_src_clusterstat.m computes cluster-based permutation test.

### (5b) all_src_clusterstat_power.m

see ~/pconn_all/all_src_clusterstat_power.m computes cluster-based permutation test.

### (6) all_src_plot.m

create source plots with statistical masks