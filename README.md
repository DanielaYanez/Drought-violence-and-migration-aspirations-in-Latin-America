# Drought-violence-and-migration-aspirations-in-Latin-America
R code used for data analysis for the article 'Drought and violence shape aspirations to migrate across Latin America'

This code uses two datasets: Latinobarómetro (https://www.latinobarometro.org/data) and SPEI (https://spei.csic.es/database.html). 
The first must contain individual-level data, while the second must have values based on geolevel1, both for the period 2002-2024.
The Latinobarómetro must exclude values from Spain, and missing values regarding migration aspirations and crime exposure. The SPEI must exclude values which cannot be matched to the NUTS-2 level for each observation in the Latinobarómetro.

For more details on the data used, please refer to the Methods, Data section of the article.

This repository contains: 
1. Fixed-effects regression.
2. Structural Equation Modelling (Mediation Analysis).
3. Heterogeneity analysis.
