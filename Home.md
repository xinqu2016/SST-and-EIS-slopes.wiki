Welcome to the SST-and-EIS-slopes wiki!
# Overview
A heuristic model was developed in Qu et al. (2014) to understand change in marine low cloud cover (LCC) simulated in CMIP3 and CMIP5 models. The model's premise is that simulated LCC changes can be interpreted as a linear combination of contributions from two cloud-controlling factors, sea surface temperature (SST) and the strength of the inversion capping the atmospheric boundary layer (measured by the estimated inversion strength, EIS). The key parameters in this heuristic model are the LCC's sensitivities to SST and EIS, referred to as the SST and EIS slopes, respectively. These two slopes are computed based on interannual variability in the 20th century via multiple regression analysis. 

# Details
One code in this repository computes the annual-mean time series of EIS based on the 20th-century simulations done with 18 CMIP5 models. It takes in three variables, air temperature (ta), surface air temperature (tas) and surface pressure (sp). These calculations follow Wood and Bretherton (2006).

The second code performs the multiple regression analysis using low cloud cover, EIS and SST time series. Note that the calculations to obtain low cloud cover are not included in this script.

The two figures are taken from Figs. 13 and 14 of Qu et al. (2014). They show the model-specific values of SST and SST slopes, color-coded according to the type of PBL and cloud parameterizations used by the models. These data are included in a netcdf file.

# References and knowledgements
Qu, X., A. Hall, S. A. Klein, P. M. Caldwell, 2014: On the spread of changes in marine low cloud cover in climate model simulations of the 21st century. 42: 2603-2626. DOI 10.1007/s00382-013-1945-z.

Wood, R. and C. Bretherton, 2006: On the relationship between stratiform low cloud cover and lower-tropospheric stability. J. Clim. 19:6425-6432.

We acknowledge the modeling groups, the Program for Climate Model Diagnosis and Intercomparison (PCMDI) and the WCPR's Working Group on Coupled Modeling (WGCM) for their roles in making available the WCPR CMIP3 and CMIP5 multi-model datasets. Support of these datasets is provided by the Office of Science, U.S. Department of Energy.
