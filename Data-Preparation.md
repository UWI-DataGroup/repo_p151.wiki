#### Data Preparation
The data preparation for our COVID-19 regional surveillance takes place as three distinct phases<br> 
1. Importing data
2. Data restrictions
3. Calculation of global macros for use in subsequent outputs
<br>


**1. Importing Data**<br>
Stata file: `covidprofiles_001_readdata_owid_v5.do`<br>
Filepath: `X:\OneDrive - The University of the West Indies\repo_datagroup\repo_p151\covidprofiles_run.do`<br>

We import data directly from three sources (OWID, ECDC, Johns Hopkins). This direct importation ensures that the latest data are always available at each new run of the algorithms. We use `python` code embedded in our Stata algorithm for much of this importation process. The data are collated each morning, primarily by the ECDC of the European Union. See [Data Sources](https://github.com/UWI-DataGroup/repo_p151/wiki/Data-Sources "Data Sources") for details of these data sources. This external ECDC data update is generally completed by 10:00 Central European Time each day. Our algorithm checks that the latest data are available before continuing - an error message is displayed if the latest data are not yet available, and the algorithm stops.<br>
<br>

**2. Data Restrictions**<br>
Stata file: `covidprofiles_002_initialprep_v5.do`<br>
Filepath: `X:\OneDrive - The University of the West Indies\repo_datagroup\repo_p151\covidprofiles_002_initialprep_v5.do`<br>

On importation, the data include information on all countries (Admin0 data) and many country sub-regions (Admin1 and Admin2 level data). This algorithm restricts our data to our 20 CARICOM member states and our chosen comparator countries. These countries are listed in the table below. The algorithm assigns the associated ISO-3 text code for each country. Finally, the algorithm performs minor cleaning related to missing COVID-19 case-number entries early in the outbreak for some countries. The missing entries are usually days with `zero` case counts. This completion is important to ensure that the count of days since first case (reported in country-level briefings) is accurate. 

<details><summary> 

**Countries and Territories included in COVID-19 Surveillance**</summary>

| **ISO code** | **Country** |
|----------|--------------------------------------------------------|
| **CARICOM**| **Full and Associate members** |
| AIA| Anguilla |
| ATG | Antigua and Barbuda |
| BHS | The Bahamas |
| BLZ | Belize |
| BMU| Bermuda|
| BRB |Barbados |
| CYM | Cayman Islands |
| DMA |Dominica |
| GRD | Grenada |
| GUY | Guyana |
| HTI | Haiti |
| JAM | Jamaica |
| KNA | St Kitts and Nevis |
| LCA | St Lucia |
| MSR | Montserrat |
| SUR | Suriname |
| TCA | Turks and Caicos Islands |
| TTO | Trinidad and Tobago |
| VCT | St Vincent and the Grenadines |
| VGB | British Virgin Islands |
| **CARIBBEAN**| **Additional Caribbean countries** |
| CUB | Cuba |
| DOM | Dominican Republic |
| **COMPARATORS** | **International comparator countries** |
| GBR | United Kingdom |
| ISL | Iceland |
| KOR | South Korea |
| NZL | New Zealand |
| SGP | Singapore |
| USA | United States of America |
</details>
<br>


**3. Calculation of Global Macros**<br>
Stata file: `covidprofiles_003_metrics_v5.do`<br>
Filepath: `X:\OneDrive - The University of the West Indies\repo_datagroup\repo_p151\covidprofiles_003_metrics_v5.do`<br>

This algorithm creates a series of global metrics that are then used as dynamic items of information, mostly used in the graphical displays and in the auto-generated PDFs. The macros include things like scalar values for new cases and new deaths over past 24 hours in each country, cumulative cases and deaths in each country, date of first confirmed case, and so on. The global macros we currently use in the various outputs are given below. <br> 

<details><summary> 

**Available Global Macros**</summary>

| **macro name** | **macro description** |
|----------|--------------------------------------------------------|
| **OVERALL** | **SINGLE VALUE FOR WHOLE REGION** |
| m01 | Cumulative number of confirmed cases|
| m02 | Cumulative number of confirmed deaths |
| m03 | Date of first confirmed case |
| m04 | Date of first confirmed death |
| m05 | Number of days since first confirmed case |
| m06 | Number of days since first confirmed death |
| m60 | Number of new confirmed cases in past -- 1-day |
| m61 | Number of new confirmed deaths in past -- 1-day |
| m62 | Number of new confirmed cases in past -- 7-days |
| m63 | Number of new confirmed deaths in past -- 7-days |
| m64 | Number of new confirmed cases in past -- 14-days |
| m65 | Number of new confirmed deaths in past -- 14-days |
| m66 | Number of new confirmed cases in past -- 21-days |
| m67 | Number of new confirmed deaths in past -- 21-days |
| **COUNTRY-LEVEL** | **VALUE FOR EACH COUNTRY ISO CODE (AIA, ATG, BHS, etc)** |
| m01_[iso] | Cumulative number of confirmed cases |
| m02_[iso] | Cumulative number of confirmed deaths |
| m03_[iso] | Date of first confirmed case |
| m04_[iso] | Date of first confirmed death |
| m05_[iso] | Number of days since first confirmed case  |
| m06_[iso] | Number of days since first confirmed death |
| m60_[iso] | Confirmed cases in past 1-day |
| m61_[iso] | Confirmed deaths in past 1-day |
| m62_[iso] | Confirmed cases in past 7-days |
| m63_[iso] | Confirmed deaths in past 7-days |
| m64_[iso] | Confirmed cases in past 14-days  |
| m65_[iso] | Cconfirmed deaths in past 14-days |
| m66_[iso] | Confirmed cases in past 21-days  |
| m67_[iso] | Confirmed deaths in past 21-days |</details>
| **CARICOM** | **VALUE FOR 20 CARICOM COUNTRIES** |
| m01caricom | Cumulative number of confirmed cases |
| m02caricom | Cumulative number of confirmed deaths |
| m60caricom | Confirmed cases in past 1-day |
| m61caricom | Confirmed deaths in past 1-day |
| m62caricom | Confirmed cases in past 7-days |
| m63caricom | Confirmed deaths in past 7-days |
| m64caricom | Confirmed cases in past 14-days  |
| m65caricom | Cconfirmed deaths in past 14-days |
| m66caricom | Confirmed cases in past 21-days | <br>

