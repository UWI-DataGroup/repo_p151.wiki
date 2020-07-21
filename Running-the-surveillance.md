We currently run the surveillance *every morning*, usually between 06:00 and 07:00 Eastern Standard Time. Contact Ian Hambleton (ian.hambleton@cavehill.uwi.edu) for more information on this process. The process is broadly as follows. 

**1. Run Stata file:** `covidprofiles_run.do`<br>
Run all code to produce daily briefings, regional briefing, regional heatmaps, weekly summary and presentation slides. This involves invoking a single Stata `do` file `covidprofiles_run.do` that in turn calls all other `do` files. The core of the `covidprofiles_run` do file is as follows:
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

The first `do` file to be called  (`covidprofiles_001_readdata_owid_v5.do`) includes the following code block, which checks for the existence of the latest COVID-19 source data. An error message is displayed if the latest data are not yet available, and the algorithm stops. If this error message occurs, simply re-run `covidprofiles_run.do` at intervals - perhaps every 30 minutes - until the data are available and the error message is no longer displayed.

```php
** Does data for latest data exist?
** IF NOT - stop program, and report error code
   preserve
      use "`datapath'\version01\1-input\count_owid", clear
      local t1 = c(current_date)
      gen today = d("`t1'")
      format today %tdNN/DD/CCYY
      rename date date_orig 
      gen date = date(date_orig, "YMD", 2020)
      format date %tdNN/DD/CCYY
      drop date_orig
      order date 
      egen today_dataset = max(date)
      format today_dataset %tdNN/DD/CCYY
      if (today_dataset < today ) {
         dis as error "The data for today ($S_DATE) are not yet available."
         exit 301
      }
   restore 
```

**2. Move generated PDF files to website**<br>
Since early April, Prof Hambleton has been auto-generating new sub-folders each day that contain the PDF briefings. The briefings are located in the CaribData Sharepoint repository. This CaribData COVID-19 file repository [can be accessed here](https://theuwi.sharepoint.com/:f:/s/CaribData2/EgMbHBBRiR9Llit4_EnnLSABM4cDdtXGbFQGyiJcKXYbqQ?e=jO5fh0). The repository is accessible to anyone with a *__cavehill__* email address. If you need access to this file repository and do not have a *__cavehill__* email address, please contact Jacqui Campbell (jaqueline.campbell@cavehill.uwi.edu). The code that defines the location of these PDF files is at the start of each of the following `do` files (every `do` file that generates a PDF output):<br>
   * *Country briefings:* `covidprofiles_004_country_v5.do`<br>
   * *Regional briefings:* `covidprofiles_005_region1_v5.do`<br>
   * *Regional heatmaps:* `covidprofiles_006_region2_v5.do`<br>
   * *Weekly summary:* `covidprofiles_008_weeklysummary_v5.do`<br>
   * *Presentation slides:* `covidprofiles_007_slides.do`<br>

The code for folder auto-generation can be found in the header of these `do` files. The code for *01 country_summaries* is presented below. For regional reports, create a parent folder as *02 regional_summaries*. For presentations, create parent folder as *03 presentations*. For weekly summaries, create parent folder as *04 weekly_summary*.<br>

Each morning, a new sub-folder is created within each of these 4 PDF locations. The sub-folder will be the latest date (ie `21-Jul-2020` and so on). The files can then be copied from this location and uploaded to the [COVID-19 surveillance website](https://moodle.caribdata.org/lms/).

```php
** ! Record today's date 
     local c_date = c(current_date)
     local today = lower(subinstr("`c_date'", " ", "_", .))
** ! Save Reports to new folder
** ! This contains a local Windows-specific location (change as needed)
     local parent "X:\The University of the West Indies\CaribData - Documents\COVID19Surveillance\PDF_Briefings\01 country_summaries"
     cap mkdir "`parent'\\`today'
     local syncpath "X:\The University of the West Indies\CaribData - Documents\COVID19Surveillance\PDF_Briefings\01 country_summaries\\`today'"
```

**3. Surveillance maintenance / housekeeping**<br>
Certain aspects of the code must be monitored, and updated from time to time to keep the code clean and current. I would recommend doing this housekeeping once a week, perhaps on the day before the weekly email is sent (so each Wednesday, as the email is sent each Thursday morning - see below for more information on this weekly email). Weekly housekeeping jobs include:

| **Job** | **Applies to** | Description |
|--------|----------|----------|
| Create **weekly** PDF folders| `in Sharepoint - CaribData`| Each day, new sub-folders are auto-generated on the CaribData sharepoint site containing the latest PDF briefings. These sub-folders are named according to date (eg `21_Jul_2020` and so on). Each week, you should create a folder and move the latest dates into that folder. Go to the Sharepoint site, [which is here](https://theuwi.sharepoint.com/:f:/s/CaribData2/EgMbHBBRiR9Llit4_EnnLSABM4cDdtXGbFQGyiJcKXYbqQ?e=jO5fh0). The weekly folders are numbered (eg. `016 Jul 13th to Jul 19th`). Create the next numbered weekly folder, and place updates from the previous week into that folder. |
| Johns Hopkins data import| `covidprofiles_001_readdata_owid_v5.do`| We import three data sources (OWID, ECDC, Johns Hopkins). OWID and ECDC are imported using `python` code and this code is relatively fast. The third data source from JH needs cleaning during importation to correct structural differences to variable content over time. This takes time. It may be that eventually we decide to remove this data importation from our code. As of 21-JUL-2020, the JH data source is not vital to operations. |
| Country Y-axis values| `covidprofiles_004_country_v5.do`| The growth curve graphic including international comparators includes pre-specified y-axis  values that may occassionally need updating. This can be adapted in the `do` file `graph twoway` command (after the comment *Graphic 2*) |
| Heatmap X-axis dates| `covidprofiles_006_region2_v5.do`| Each heatmap includes latest available date on far-right of x-axis. This latest date increases by 1-day each morning. From time to time, add an extra date onto the x-axis to keep appropriate date spacing between dates (10-day or 1-month spacing depending on heatmap) |
| Heatmap legends| `covidprofiles_006_region2_v5.do`| The heatmap legends may from time to time need updating to best reflect the numbers in those countries with the highest numbers of reported cases and deaths. These legends can be adapted within the `heatplot` commands. |
| Weekly Summary  | `covidprofiles_008_weeklysummary_v5.do` | Much of this weekly summary is automated, and this was originally created to semi-automate the email circulation each Thursday. However, the interpretation will need updating from time to time, and I recommend that you read the weekly summary each week (suggest each Wednesday) to assess whether it needs alteration |
| Additional OWID data | `covidprofiles_001_readdata_owid_v5.do` | We currently import data on `cases` and `deaths` from OWID. More variables are available from the same GitHub location, although the information is not always available for all countries. Additional variables that could be imported include: `population size` `population density` `age data` `gdp per capita` `cvd death rate` `diabetes prevalence` `smokers` `handwashing facilities` `hospital beds per 1000` `life expectancy`. Additional new variables are being occasionally added to this dataset. |

**4. Weekly email to COVID-19 email circulation**<br>
Each Thursday, an email should be sent to a circulation of personnel from UWI, CDEMA, CARPHA, PAHO, CARICOM and elsewhere. People on this list are all involved in some way in the regional response. Professor Hambleton has been sending this email since early April. Each week, the text in the weekly summary PDF can be pasted into the email as a summary of the COVID-19 outbreak across the CARICOM members over the past 7 days. A copy of the email from early July is below.

<details><summary> 

**_The weekly email in July looked like this_** </summary>

![Daily Briefing](https://github.com/UWI-DataGroup/repo_p151/blob/Caribbean-COVID19-surveillance-version3/example_weekly_email.jpg)

</details>

You should use BCC (not To or CC) to include everyone in the list. You should check the text of the weekly summary for accuracy each week *before* you send the email. 