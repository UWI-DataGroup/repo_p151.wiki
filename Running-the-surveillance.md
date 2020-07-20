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

**2. Move generated PDF files to a shared space**<br>
Since early April, Prof Hambleton has been auto-generating a new folder on his PC each day using the following code. This code is at the start of each of the following `do` files (every `do` file that generates a PDF output):<br>
   * *Country briefings:* `covidprofiles_004_country_v5.do`<br>
   * *Regional briefings:* `covidprofiles_005_region1_v5.do`<br>
   * *Regional heatmaps:* `covidprofiles_006_region2_v5.do`<br>
   * *Weekly summary:* `covidprofiles_008_weeklysummary_v5.do`<br>
   * *Presentation slides:* `covidprofiles_007_slides.do`<br>

The code for folder auto-generation can be found in the header of these `do` files. The code for *01 country_summaries* is presented below. For regional reports, create a parent folder as *02 regional_summaries*. For presentations, create parent folder as *03 presentations*. For weekly summaries, create parent folder as *05 weekly summary*.

```php
** ! Record today's date 
     local c_date = c(current_date)
     local today = lower(subinstr("`c_date'", " ", "_", .))
** ! Save Reports to new folder
** ! This contains a local Windows-specific location (change as necessary)
     local parent "C:\Users\Ian Hambleton\Sync\Link_folders\COVID19 Surveillance Updates\01 country_summaries"
     cap mkdir "`parent'\\`today'
     local syncpath "C:\Users\Ian Hambleton\Sync\Link_folders\COVID19 Surveillance Updates\01 country_summaries\\`today'"
```



