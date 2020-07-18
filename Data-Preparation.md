#### Data Preparation

<details><summary> 

**Importing Data** </summary><blockquote>
> Stata file: `covidprofiles_001_readdata_owid_v5.do`
> Filepath: C:\Sync\OneDrive - The University of the West Indies\repo_datagroup\repo_p151\
Data imported directly from THREE data sources (OWID, ECDC, Johns Hopkins). See 
This allows the variable `var` to take on each of the listed values, 1 at a time. For example, the code below allows us to tabulate each of the FOUR variables above, using the local macro `var`.

>`local` var education coi sex age  
>`tab1` continuous  
>`codebook` continuous  
>`summarize` continuous 
  
We'll use local macros every time we construct a `forvalues` or `foreach` loop.
  
</blockquote></details>




covidprofiles_001_readdata_owid_v5.do
C:\Sync\OneDrive - The University of the West Indies\repo_datagroup\repo_p151\covidprofiles_001_readdata_owid_v5.do

covidprofiles_002_initialprep_v5.do
C:\Sync\OneDrive - The University of the West Indies\repo_datagroup\repo_p151\covidprofiles_002_initialprep_v5.do

covidprofiles_003_metrics_v5.do
C:\Sync\OneDrive - The University of the West Indies\repo_datagroup\repo_p151\covidprofiles_003_metrics_v5.do