# Drought-violence-and-migration-aspirations-in-Latin-America
R code used for data analysis for the article 'Drought and violence shape aspirations to migrate across Latin America'

This code uses two datasets combined: Latinobarómetro (https://www.latinobarometro.org/data) and SPEI (https://spei.csic.es/database.html). 
The first must contain individual-level data, while the second must have values based on geolevel1, both for the period 2002-2024.
The Latinobarómetro must exclude values from Spain, and missing values regarding migration aspirations and crime exposure. The SPEI must exclude values which cannot be matched to the geolevel1 level (first administrative unit below national) for each observation in the Latinobarómetro.

For more details on the data used, please refer to the Methods, Data section of the article.

# This repository contains: 
1. Fixed-effects regression.
2. Structural Equation Modelling (Mediation Analysis).
3. Heterogeneity analysis.
4. A simulated dataset to test the code.

# System requirements
- Operating system: These codes have been created and tested on macOS 26.6.2
- R 4.5.3 (https://cran.r-project.org) and, optionally, RStudio 2025.05.0+496 (https://posit.co)
- Suggested packages: sf (v1.1.0), terra (v1.8.54), raster (v3.6.32), exactextractr (v0.10.0), RcppRoll (v0.3.1), parallel (v4.5.3), foreach (v1.5.2), doParallel (v1.0.17), data.table (v1.17.8), dplyr (v1.1.4), tidyr (v1.3.1), tidyverse (v2.0.0), lubridate (v1.9.4), haven (v2.5.5), readxl (v1.4.5), labelled (v2.15.0), sjlabelled (v1.2.0), rlang (v1.3.0), countrycode (v1.6.1), fixest (v0.12.1) and lavaan (v0.6.20).
- No special hardware is required.
- 
# Installation
There is nothing to install apart from R and the packages. Typical set-up time: less than 5 minutes.
example: install.packages(c("sf", "fixest", "lavaan", ...))

# Demo
1. Download the repository and open the R console in its folder.
2. Load the simulated data: dataset <- readRDS("simulated_data.rds")
3. Run each script. Order is suggested and follows the logic of the article, but each can be run separately. The outcomes are associated with the listed results in the article and supplementary materials. 
The simulated data are random and only test that the code runs. They don't reproduce the results in the paper.
