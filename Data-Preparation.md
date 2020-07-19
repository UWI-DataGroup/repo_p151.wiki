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


