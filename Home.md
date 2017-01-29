Welcome to the SST-and-EIS-slopes wiki!
# Overview
This metric includes the sensitivity parameters of tropical marine low cloud cover (LCC) to two key cloud-controlling factors, the strength of the inversion capping the atmospheric boundary layer (measured by the estimated inversion strength, EIS) and sea surface temperature (SST).  These parameters were developed as part of a heuristic model used to interpret change in LCC simulated in general circulations models (GCMs). The heuristic model's premise is that simulated LCC changes can primarily be interpreted as a linear combination of contributions from EIS and SST. For a given GCM, the respective contributions of EIS and SST are computed by multiplying (1) the sensitivity of LCC to EIS and SST variations, by (2) the climate-change signal in EIS or SST. The heuristic model is remarkably skillful, capturing a large portion of the variance of LCC changes across different GCMs. In particular, its SST term dominates, accounting for much of the spread in simulated LCC changes.

# Details
One code in this repository computes the annual-mean time series of EIS based on the 20th-century simulations done with 18 CMIP5 models. It takes in three variables, air temperature (ta), surface air temperature (tas) and surface pressure (sp). These calculations follow Wood and Bretherton (2006).

The second code performs the multiple regression analysis using low cloud cover, EIS and SST time series. Note that the calculations to obtain low cloud cover are not included in this script.

The two figures are taken from Figs. 13 and 14 of Qu et al. (2014). They show the model-specific values of SST and SST slopes, color-coded according to the type of PBL and cloud parameterizations used by the models. These data are included in a netcdf file.

# References and knowledgements
Qu, X., A. Hall, S. A. Klein, P. M. Caldwell, 2014: On the spread of changes in marine low cloud cover in climate model simulations of the 21st century. 42: 2603-2626. DOI 10.1007/s00382-013-1945-z.

Wood, R. and C. Bretherton, 2006: On the relationship between stratiform low cloud cover and lower-tropospheric stability. J. Clim. 19:6425-6432.

We acknowledge the modeling groups, the Program for Climate Model Diagnosis and Intercomparison (PCMDI) and the WCPR's Working Group on Coupled Modeling (WGCM) for their roles in making available the WCPR CMIP3 and CMIP5 multi-model datasets. Support of these datasets is provided by the Office of Science, U.S. Department of Energy.
