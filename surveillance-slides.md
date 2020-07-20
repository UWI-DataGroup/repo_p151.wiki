Stata file: `covidprofiles_007_slides.do`<br>
Many of the summary statistics and graphics produced for our various COVID-19 briefings are brought together in 31 slides for use in presentations. The slides acn be used as is (in DF format) or the graphics copied and pasted into preferred presentation software (eg MS PowerPoint).

<details><summary> 

**Countries and Territories in the Slides**</summary>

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

<details><summary> 

**Presentation Slides look like this** </summary>

![Daily Briefing](https://github.com/UWI-DataGroup/repo_p151/blob/Caribbean-COVID19-surveillance-version3/example_slides.jpg)

</details>

#### The Algorithm<br>
The algorithm has two distinct blocks, and we summarise each of these blocks below:
* __Block 1:__ Data preparation
* __Block 2:__ Structuring and generating the daily briefing as a PDF file

#### *Block 1: Final data preparation*<br>
* Recording further metrics for use in the PDF output 

#### *Block 2: Structuring the daily briefing as a PDF file*<br>
Using the `putpdf` suite of commands, we format and generate a one-page PDF file for these presentation slides. The many `putpdf` sub-commands are used to format every aspect of the PDF layout. An `if` and `elseif` structure is included in the `putpdf` commands to list each country (but only those countries) with 1 or more confirmed case in the past 7 days. Additional commentary is available in the algorithm itself. New PDF files are created each day using the following filename structure:

```python
** Stata code to assign filename by iso code and by current date 
local c_date = c(current_date)
local date_string = subinstr("`c_date'", " ", "", .)
putpdf save "`syncpath'/covid19_weeklysummary_version5_`date_string'", replace
```

