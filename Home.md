# Nov 8, 2019 group meeting
## Data issues
We discussed the two most common data flags and decided how we would handle them:
* Flag 4: we will choose the month for which average abundance (across years) is greatest
* Flag 11: we will most likely drop these studies because there is not enough information to assign observations to year-month. We may follow up by emailing PIs but for now we will skip these. 

We also discussed some data problems. Marion found some data sets are missing abundance observations. **Aldo** is in charge of troubleshooting these. As other people encounter data issues, adding notes to the spreadsheet (like Marion did) will be helpful. 

There are still some issues with structured data sets that we need to sort out. **Bene** is working on this with help from **Aldo**.

## Covariates
We will limit covariate data collection to variables that could be easily collected for LTER sites or studies, and species traits that we can easily get through existing databases.
* Biome information will be assigned to each LTER site. Are there any other LTER site characteristics we want? **Tom** will create a new tab in the spreadsheet for LTER site biome.
* In many cases "species' traits" can be assigned to an entire study. For example, insect studies will have all ectothermic species and bird studies will have all endothermic species regardless of species identity. **Tom** will create a new tab in the spreadsheet to store values that can be assigned as species' traits. 
* We will use online databases wherever we can, even if it's only for a subset of the species or studies. For example, we will use a plant database like TRY or BIEN for the plant studies. **Dan** will investigate what database options are available for animals. 

## Climate simulations
We will "do everything".
### Retrospective
* We will estimate the variance effect in the overall historical climate record, as well as break this down as a time series to see if there are temporal trends. 
### Prospective
* We will derive climate predictions for each site using ClimateNA, to make specific predictions about variance effects under future climates.
* We will also do simulation experiments to independently and jointly manipulate climate means and variances by arbitrary amounts. 
* **Tom** will do the climate simulations. 

## Miscellany
* **Bene** will figure out how to pull slope coefficients from linear gams. 