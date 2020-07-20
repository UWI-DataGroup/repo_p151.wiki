### Regional Briefing.
Stata file: `covidprofiles_005_region1_v5.do`<br>
Every morning we post a summary regional situation update for all 20 Caribbean countries and territories: 15 CARICOM member states and 5 Associate members. The 20 countries included in our summary regional briefing are as follows:

<details><summary> 

**Countries and Territories with a Regional Surveillance Briefing**</summary>

| **ISO code** | **Country** | **CARICOM member type** |
|----------|--------------------------------------------------------|-------|
| AIA| Anguilla | Associate | 
| ATG | Antigua and Barbuda | Full |
| BHS | The Bahamas | Full |
| BLZ | Belize | Full |
| BMU| Bermuda| Associate |
| BRB |Barbados | Full |
| CYM | Cayman Islands | Associate |
| DMA |Dominica | Full |
| GRD | Grenada | Full |
| GUY | Guyana | Full |
| HTI | Haiti | Full |
| JAM | Jamaica | Full |
| KNA | St Kitts and Nevis | Full |
| LCA | St Lucia | Full |
| MSR | Montserrat | Full |
| SUR | Suriname | Full |
| TCA | Turks and Caicos Islands | Associate |
| TTO | Trinidad and Tobago | Full |
| VCT | St Vincent and the Grenadines | Full |
| VGB | British Virgin Islands | Associate |
</details>
<br>

The regional briefing is structured as follows, with a separate section for the 6 United Kingdom Overseas Territories:
* A header, giving date of briefing and contact information
* The aim of the briefing
* A Table, summarising the numbers of confirmed OVID-19 cases and deaths across the region
* 1 row per country - summarising confirmed cases, confirmed deaths, and case growth rate
<br>
  
<details><summary> 

**The Regional Briefing looks like this** </summary>
*__Page 1__*
![Daily Briefing](https://github.com/UWI-DataGroup/repo_p151/blob/Caribbean-COVID19-surveillance-version3/example_regional_briefing_Page_1_20p.jpg)
*__Page 2__*
![Daily Briefing](https://github.com/UWI-DataGroup/repo_p151/blob/Caribbean-COVID19-surveillance-version3/example_regional_briefing_Page_2_20p.jpg)
*__Page 3__*
![Daily Briefing](https://github.com/UWI-DataGroup/repo_p151/blob/Caribbean-COVID19-surveillance-version3/example_regional_briefing_Page_3_20p.jpg)
*__Page 4__*
![Daily Briefing](https://github.com/UWI-DataGroup/repo_p151/blob/Caribbean-COVID19-surveillance-version3/example_regional_briefing_Page_4_20p.jpg)

</details>

#### The Algorithm<br>
The algorithm has three distinct blocks, and we summarise each of these blocks below:
* __Block 1:__ Data preparation
* __Block 2:__ Producing the graphics
* __Block 3:__ Structuring the daily briefing as a PDF file

#### *Block 1: Final data preparation*<br>
* Confirmed cases are smoothed (3-day average)  
* Several additional `global macros` are created for use in the automated PDF creation
* The code is re-formatted using `reshape long` to enter into a subsequent `foreach` loop.
* This `foreach` loop includes code block 2 (graphics creation).

#### *Block 2: Producing the graphics*<br>
Using the `foreach` loop, the algorithm produces _three_ graphs for each included country.
   * _Graph 1_: Cumulative cases as a histogram, with overlaid smoothed curve. Linear scale.
   * _Graph 2_: Cumulative deaths as a histogram, with overlaid smoothed curve. Linear scale.
   * _Graph 3_: Growth rate of country, with background distribution of all other CARICOM countries. This growth rate displays the number of cases on a different scale (called a logarithm scale). This gives us the growth rate over time, and is good for comparing progress against other countries.The shaded region behind the country growth curve is the range of outbreak growth for the remaining countries and territories. There are 14 CARICOM member states and 6 UKOTS included in this briefing, so this shaded region includes 19 countries. This range is represented by percentiles (darker blue region represents 25th to 75th percentile, lighter blue region represents 5th to 95th percntiles). All curves and regions are 7-day smoothed averages. 

#### *Block 3: Structuring the regional briefing as a PDF file*<br>
Using the `putpdf` suite of commands, we format and generate a four-page PDF file for the CARICOM region, stratifying the briefing into the 14 full CARICOM members (pages 1 and 2 of the briefing) and the UKOTS (page 3 of the briefing). Note that Montserrat is included with the UKOTS, but is also a full CARICOM member. The many `putpdf` sub-commands are used to format every aspect of the PDF layout. Additional commentary is available in the algorithm itself. A PDF file is created each day using the following filename structure:

```python
** Stata code to assign filename by iso code and by current date 
local c_date = c(current_date)
local date_string = subinstr("`c_date'", " ", "", .)
putpdf save "`syncpath'/covid19_trajectory_regional_version5_`date_string'", replace
```
