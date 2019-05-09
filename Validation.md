# Validation
Beyond simple unit tests, models implemented in `smelt` are also validated to
ensure they are able to produce reasonable results for the scenarios they were
designed for. The following sections present validation results for stochastic
models currently implemented in `smelt`.

## Predictive model for site specific simulation of ground motions based on earthquake scenarios - Vlachos et al. (2018)
This model is based on the work presented in [Vlachos et
al. (2018)](https://onlinelibrary.wiley.com/doi/abs/10.1002/eqe.2948). This model allows users
to generate synthetic seismic ground acceleration time histories for specific scenarios based
on regression relations developed using a subset of the NGA-West2 database. The model takes
as inputs the moment magnitude, closest-to-site distance, and average shear-wave velocity in the
top 30 m at the site of interest.

### Power Spectra Comparison

[[images/psPlot_Livermore.png]]

[[images/psPlot_Parkfield.png]]
