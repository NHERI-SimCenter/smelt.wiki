# Validation
Beyond simple unit tests, models implemented in `smelt` are also
validated to ensure they are able to produce reasonable results for
the scenarios they were designed for. The following sections present
validation results for stochastic models currently implemented in
`smelt`.

## Predictive model for site specific simulation of ground motions based on earthquake scenarios - Vlachos et al. (2018)
This model is based on the work presented in [Vlachos et
al. (2018)](https://onlinelibrary.wiley.com/doi/abs/10.1002/eqe.2948). This
model allows users to generate synthetic seismic ground acceleration
time histories for specific scenarios based on regression relations
developed using a subset of the NGA-West2 database. The model takes as
inputs the moment magnitude, closest-to-site distance, and average
shear-wave velocity in the top 30 m at the site of interest.

### Power Spectra Comparison
The first step in the validation of the `smelt` implementation was to
verify that the correct power spectrum is produced for the two cases
shown in [Vlachos et
al. (2016)](https://www.sciencedirect.com/science/article/pii/S0267726115002468). In
this work, two non-rotated NGA ground motion records are utilized to
generate the entire set of fitted model parameters. By directly
setting these model parameters, the power spectrum generated in
`smelt` using the bimodel Kanai-Tajima power spectrum described in
Vlachos et al. (2016) can be directly compared to the power spectre
presented in Vlachos et al. (2016).

The two NGA records used were the component 70 of the San Ramon First
Station recording (NGA Sequence Number 215) of the Livermore-01 1980
earthquake, and the component 320 of the Cholame-Shandon Array &#35; 8
recording (NGA Sequence Number 31) of the Parkfield 1966
earthquake. The figure below shows a comparison of the power spectra
generated using the `smelt` implementation of the Vlachos et
al. (2018) model and the MATLAB implementation provided by the model
developers. In both cases, the model parameters were set to the values
specified in Vlachos et al. (2016) for the Livermore-01 record. As
can be seen in this figure, the generated power spectra are practically
identical and are consistent with the estimated power spectra presented
in Vlachos et al. (2016).

[[images/psPlot_Livermore.png]]

Similarly, the plot below shows the comparison of the power spectra
for the Parkfield record generated using `smelt` and the MATLAB
implementation provided by the model developers. Again, the power
spectra are identical and are consistent with estimated power spectra
presented in Vlachos et al. (2016).

[[images/psPlot_Parkfield.png]]

### Simulation of Ground Motions for a given Earthquake Scenario
The next step in the `smelt` implementation validation was to compare
the simulated ground motion time histories against both the MATLAB
implementation provided by the model developers as well as the
NGA-West2 ground motion prediction equations (GMPEs). Given the stochastic
nature of the simulations, the only way to check the implementation was
by considering an ensemble of generated motions.

[[images/increaseM.png]]

[[images/increaseR.png]]

[[images/increaseV.png]]
