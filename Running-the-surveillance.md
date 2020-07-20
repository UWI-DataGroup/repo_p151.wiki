Running the Surveillance
We currently run the surveillance *every morning*, usually between 06:00 and 07:00 Eastern Standard Time. Contact Ian Hambleton (ian.hambleton@cavehill.uwi.edu) for more information on this process. The process is as follows. 

**1. Run Stata file:** `covidprofiles_run.do`<br>
Run all code to produce daily briefings, regional briefing, regional heatmaps, weekly summary and presentation slides. This involves invoking a single Stata `do` file `covidprofiles_run.do` that in turn calls all other `do` files. The core of the do file is as follows:
```php
** LoadData
do "`logpath'\covidprofiles_001_readdata_owid_v5"
** PrepareData
do "`logpath'\covidprofiles_002_initialprep_v5"
do "`logpath'\covidprofiles_003_metrics_v5"
** CountryProfiles
do "`logpath'\covidprofiles_004_country_v5"
** RegionalProfiles
do "`logpath'\covidprofiles_005_region1_v5"
do "`logpath'\covidprofiles_006_region2_v5"
** SlideDeck
do "`logpath'\covidprofiles_007_slides"
** WeeklySummary
do "`logpath'\covidprofiles_008_weeklysummary_v5"
```

**2. Move generated PDF files to a shared space
Since early April, Prof Hambleton has been auto-generating a new folder each day 

