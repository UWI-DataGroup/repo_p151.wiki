### Country Briefing.
Stata file: `covidprofiles_004_country_v5.do`<br>
Every morning we post a situation update for 20 Caribbean countries and territories: 15 CARICOM member states and 5 Associate members. The 20 countries that have a daily briefing is as follows:

<details><summary> 

**Countries and Territories with a Daily Surveillance Briefing**</summary>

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

The daily briefing is structured as follows:
* A header, giving date of briefing and contact information
* The aim of the briefing
* A Table, summarising the numbers of confirmed OVID-19 cases and deaths in the country
* A graph, showing cumulative number of confirmed cases and deaths in the country
* A second graph, comparing the growth of the confirmed cases over time, against international comparators<br>
<br>
  
<details><summary> 

**Each Daily Briefing looks like this** </summary>

![Daily Briefing](https://github.com/UWI-DataGroup/repo_p151/blob/Caribbean-COVID19-surveillance-version3/example_daily_briefing_20p.jpg)

</details>

#### The Algorithm<br>
The algorithm has three distinct blocks, and we summarise each of these blocks below:
* __Block 1:__ Data preparation
* __Block 2:__ Producing the graphics
* __Block 3:__ Structuring and generating the daily briefing as a PDF file

#### *Block 1: Final data preparation*<br>
* Confirmed cases and deaths are smoothed (3-day average)  
* A `foreach` loop is initiated with 1 loop for each included country
* This `foreach` loop includes code block 2 (graphics creation) and code block 3 (PDF creation) 

#### *Block 2: Producing the graphics*<br>
The algorithm produces _two_ graphs
   * _Graph 1_: Cumulative cases and cumulative deaths as a histogram, with overlaid smoothed curves
   * _Graph 2_: The log() of the smoothed cumulative cases are plotted against selected international comparator countries (GBR, ISL, NZL, SGP)

#### *Block 3: Structuring the daily briefing as a PDF file*<br>
Using the `putpdf` suite of commands, we format and generate a one-page PDF file for each included country (20 briefings are created using our `foreach` loop). The many `putpdf` sub-commands are used to format every aspect of the PDF layout. Additional commentary is available in the algorithm itself. New PDF files are created each day using the following filename structure:

```python
** Stata code to assign filename by iso code and by current date 
local c_date = c(current_date)
local date_string = subinstr("`c_date'", " ", "", .)
putpdf save "`syncpath'/covid19_trajectory_`country'_version5_`date_string'", replace
```
