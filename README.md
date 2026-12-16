# DATA512 Seattle Crime Deterrance Project

# Abstract
The Seahawks Crime Deterrence Project was created to see if there is any correlation between crimes committed in Seattle between Monday nights with Seahawks games and identical nights without games. The methodology was inspired by Copus & Laqueur's study "Entertainment as crime prevention: Evidence from Chicago sports games", though negative binomial models were used in place of Poisson regressions after getting baseline counts using OLS models to control for overdispersion in the event the variance of the data is too large. I was able to notice there was no significant decline in the number of criminal cases during timeslots leading up to games and nights with no games. 

# Setup to Run Report

Create the conda environment and register it as a Jupyter kernel:

```bash
conda env create -f requirements.yml
conda activate data512-scpp
python -m ipykernel install --user --name data512-scpp
```

Then open `report_and_analysis.ipynb` and select the `data512-scpp` kernel. 

# Folder Structure
preprocessing_analysis.ipynb is the file 
'pipeline_checkpoints' is the folder that contains files prepared by preprocessing_analysis.ipynb and used by report_and_analysis.ipynb


# Links to data:

Seattle Police Department. (2026). SPD crime data: 2008-present [Data set]. City of Seattle Open Data Portal:  https://data.seattle.gov/Public-Safety/SPD-Crime-Data-2008-Present/tazs-3rd5/about_data

nflreadpy: https://github.com/nflverse/nflreadpy 

# Licensing for Public Data
mit-license: https://mit-license.org/ 