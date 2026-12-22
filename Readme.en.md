
<!-- HEADER_START: {"lang": "en"} -->


Documentation  

# Tuberculosis incidences by nationality

<br> 
<br> 
<br> 

**Maria Helmrich**&sup1;, **Teresa Domaszewska**&sup1;, **Barbara Hauer**&sup1;, & **Stefan Kröger**&sup1;

<br> 



&emsp;&emsp;&sup1; [Robert Koch Institute](https://www.rki.de/en) | [Unit 36](https://www.rki.de/fg36-en)

<br> 

**Cite**  
<!-- CITATION_START: {"citation_style": "apa", "markdown_style": "plain"} -->
Helmrich, M., Domaszewska, T., Hauer, B., & Kröger, S. (2026). Tuberculosis incidences by nationality. Zenodo. [https://doi.org/10.5281/zenodo.20506159](https://doi.org/10.5281/zenodo.20506159)
<!-- CITATION_END -->


<br>

**Abstract**    
This publication provides a dataset and an interactive report that allow for a comparison of the tuberculosis incidence rates estimated by the World Health Organization (WHO) for a country of origin with the observed incidence among individuals of the same nationality living in Germany.

The dataset and interactive report were created as part of a scientific project and supplement the accompanying publication to enable an exploratory comparison of incidence rates for different nationalities and time periods.

<br>

**Table of Contents**  

<!-- TOC_START: {"heading_depth": 2} -->
  - [Information on the dataset, the dashboard and context of origin](#information-on-the-dataset-the-dashboard-and-context-of-origin)  
  - [Content and structure of the dataset](#content-and-structure-of-the-dataset)  
  - [Guidelines for reuse of the data](#guidelines-for-reuse-of-the-data)  
<!-- TOC_END -->

<br>

<!-- HEADER_END -->


## Information on the dataset, the dashboard and context of origin  
The AWMF S3 guideline [“Tuberculosis Prevention Among New Immigrants (TB risk)”](https://register.awmf.org/de/leitlinien/detail/020-029) and other tuberculosis recommendations regarding the assessment of tubercuslosis risk by country of origin are based on estimates of tuberculosis incidence in countries of origin published by the World Health Organization (WHO).

Since the S3 guidleline states that, where available, national data from the destination country should also be taken into account, the tuberculosis incidence rates among people living in Germany with the corresponding nationality were caclulated (crude incidence rate/CIR). In some cases these differ from the WHO incidence estimates.

The dataset was created to systematically present and scientifically evaluate these differences:
> [Tuberkulose-Inzidenz_Nationalitaet.csv](https://github.com/robert-koch-institut/Tuberkulose-Inzidenzen_nach_Herkunftsland/blob/main/Tuberkulose-Inzidenz_Nationalitaet.csv)

The interactive report ["Tuberculosis incidence by nationality"](https://robert-koch-institut.github.io/Tuberkulose-Inzidenzen_nach_Herkunftsland/#/en) was published along with the dataset:
> [&#x1F310; Tuberculosis incidence by nationality](https://robert-koch-institut.github.io/Tuberkulose-Inzidenzen_nach_Herkunftsland/#/en)

The report allows users to select
*	nationality (as a proxy for country of origin),
*	calendar year, and
*	aggregation period (one year, five-year moving average, or ten-year moving average).

For each selection, the following are displayed:

* 	the estimated TB incidence in the country of origin (according to the WHO report),
* 	observed TB incidence among persons of the same nationality in Germany,
* 	sex-specific incidence rates, and
* 	the temporal trend of the WHO estimate and the observed incidence in Germany.

This report is intended solely for the exploratory visualization of published incidence estimates. The values shown do not represent individual risk estimates. For the sake of clarity and usability, the respective uncertainty intervals (95% confidence intervals) are not shown. They are, however, included in the accompanying dataset.

> Häcker B, Lange B, Hauer B, Bickel M, Bozorgmehr K, Brehm TT, et al. S3 Leitlinie: Tuberkuloseprävention bei neu zugewanderten Menschen (TB-Risk). 2025. https://register.awmf.org/de/leitlinien/detail/020-029 

### Administrative and organizational information  

The underlying data are based on tuberculosis reporting data in accordance with the Infection Protection Act (IfSG), population data from the Federal Statistical Office (DESTATIS), and estimates of tuberculosis incidence published by the WHO. The data processing, the calculation of incidence rates, and the development of the interactive report were carried out by [Unit 36 | Respiratory Infections](https://www.rki.de/fg36-en) at the RKI.

The interactive report is prepared and published by the Unit  [MF 2 | Domain Specific Data Competence Centre](https://www.rki.de/mf2-en).

The publication of validated and processed data, as well as the curation and quality management of metadata, is handled by the Unit [MF 4 | Domain Specific Data and Research Data Management](https://www.rki.de/mf4-en). Questions regarding data management can be directed to the Open Data Team at [OpenData@rki.de](mailto:OpenData@rki.de) of the Unit MF 4.


### Data collection and analysis  

The calculation of incidence rates is based on the following data sources:

*	Tuberculosis notifiable data in accordance with the Infection Protection Act (Robert Koch Institute, accessed on 01.03.2026)
*	Population data from the Federal Statistical Office (DESTATIS, [Table 12521-0002](https://genesis.destatis.de/datenbank/online/url/acf6e6af, downloaded on 18.11.2026))
* 	[WHO Global Tuberculosis Report](https://www.who.int/teams/global-programme-on-tuberculosis-and-lung-health/data) (downloaded on 18.11.2026) 

The incidence rates were calculated as

$$ Incidence = \frac{\text{Number of TB cases}_{\text{ in Germany, Nationality X}}}{\text{Population}_{\text{ in Germany, Nationality X}}} \times 100\,000. $$

The incidence rates for Germany were calculated separately by nationality. In addition, five- and ten-year moving averages were calculated.
 
The annual WHO incidence rates (`CIR_WHO`) and MDR/RR-TB rates (`rr_WHO`) correspond to the official estimates of the World Health Organization (WHO). The 5- and 10-year values were calculated by the authors as moving averages based on the corresponding annual WHO estimates. Similarly, the 5- and 10-year incidence rates for individuals of the same nationality in Germany (`CIR_total`, `CIR_m` and `CIR_f`) are calculated as moving averages based on the underlying annual surveillance data.

Further information can be found in the corresponding [publication](https://doi.org/10.1016/j.jinf.2026.106914). 

Confidence intervals:

For the TB incidence rates calculated for Germany, 95 % confidence intervals were calculated based on the Poisson distribution. For the 5- and 10-year values, the average case counts and population sizes over the respective periods were used.

For the WHO estimates, the annual uncertainty intervals reported in the [Global Tuberculosis Report](https://www.who.int/teams/global-programme-on-tuberculosis-and-lung-health/data) are provdied. The methodology used to calculate these uncertainty intervals is described in the [Technical Appendix](https://cdn.who.int/media/docs/default-source/hq-tuberculosis/technical-appendix-global-tuberculosis-report-2026.pdf?sfvrsn=ff78e7ba_7) of the report. 


#### Limitations and interpretation of the dataset

The incidence rates shown represent population-based metrics and do not allow for conclusions regarding individual risk of disease.

The published dataset does not contain underlying case counts or population sizes. Incidence rates for nationality-year combinations with an underlying population size of fewer than 1,000 people are not published and are recorded in the dataset as missing values (`-1`). The corresponding status variables mark these values as “suppressed.” For sex-specific incidence rates, the threshold value is applied to the respective sex-specific population size. The average population size is used to calculate the 5- and 10-year averages.


## Content and structure of the dataset  
The dataset includes observations for various calendar years and nationalities. The publication includes:

* 	the dataset with the calculated tuberculosis incidence rates by nationality and calendar year
* 	the dataset documentation in German and English
* 	the license file containing the terms of use for the dataset

To improve the interpretability of the published incidence estimates, incidence rates for nationality-year combinations with an underlying population size of fewer than 1,000 people are not published. For small population groups, even a single case of tuberculosis can lead to significant random fluctuations in the calculated incidence.
Such values are marked in the dataset with	`-1`.


### Calculated Tuberculosis Incidence Rates by Nationality and Calendar Year  

The data on tuberculosis incidence rates by nationality and calendar year are broken down by the following characteristics: 

* By year and aggregation period 
* Country of nationality 
* Incidence in Germany, total and by sex 
* WHO incidence rate and estimated proportion of and multidrug- and rifampicin-(MDR/RR)resistant tuberculosis in the country of origin

#### Variables and variable values  

<!-- DATA_SCHEMA_SPECIFICATION_START: {"id": "Tuberkulose-Inzidenz_Nationalitaet", "lang": "en"} -->

The file [Tuberkulose-Inzidenz_Nationalitaet.csv](https://github.com/robert-koch-institut/Tuberkulose-Inzidenzen_nach_Nationalitaet/blob/main/Tuberkulose-Inzidenz_Nationalitaet.csv) contains the variables and their values shown in the following table. A machine-readable data schema is stored in [Data Package Format](https://datapackage.org/) in [tableschema_Tuberkulose-Inzidenz_Nationalitaet.en.json](https://github.com/robert-koch-institut/Tuberkulose-Inzidenzen_nach_Nationalitaet/blob/main/Metadaten/schemas/tableschema_Tuberkulose-Inzidenz_Nationalitaet.en.json):

<!-- DATA_SCHEMA_TABLE_START -->
| Variable        | Type    | Characteristic                                                                                                 | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
|:----------------|:--------|:---------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| year            | integer | Values:<br>`≥2013`                                                                                             | Reporting year/End year of the displayed incidence estimate or rolling average (e.g., Year = 2024 refers to the 2020–2024 five-year rolling average when period = `five`).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| period          | string  | Values:<br>`five`, `one`, `ten`                                                                                | Aggregation period used for the incidence estimate. Possible values are `one` (annual estimate), `five` (5-year rolling average), and `ten` (10-year rolling average).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| country_de      | string  | Values:<br>`Afghanistan`, `Albanien`, `Algerien`, `Andorra`, `Angola`, `Antigua und Barbuda`, `Argentinien`, … | Nationality (German designation).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| country_en      | string  | Values:<br>`Afghanistan`, `Albania`, `Algeria`, `Andorra`, `Angola`, `Antigua & Barbuda`, `Argentina`, …       | Nationality (English designation as provided in the source data - WHO).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| CIR_total       | number  | Values:<br>`≥0`<br>Missing values:<br>`NA`, `-1`                                                               | Tuberculosis incidence per 100,000 persons of the same nationality living in Germany (overall population). `-1` : Numbers not displayed due to small population. `NA`: No Data.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| CIR_total_lower | number  | Missing values:<br>`NA`                                                                                        | Lower bound of the 95% Poisson confidence interval for the tuberculosis incidence (CIR_total) for the respective observation period. `NA`: Confidence interval was not calculated.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| CIR_total_upper | number  | Missing values:<br>`NA`                                                                                        | Upper bound of the 95% Poisson confidence interval for the tuberculosis incidence (CIR_total) for the respective observation period. `NA`: Confidence interval was not calculated.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| CIR_m           | number  | Values:<br>`≥0`<br>Missing values:<br>`NA`, `-1`                                                               | Tuberculosis incidence per 100,000 male persons of the same nationality living in Germany. `-1` : Numbers not displayed due to small population. `NA`: No Data.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| CIR_m_lower     | number  | Missing values:<br>`NA`                                                                                        | Lower bound of the 95% Poisson confidence interval for the tuberculosis incidence among males (CIR_m) for the respective observation period. `NA`: Confidence interval was not calculated.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| CIR_m_upper     | number  | Missing values:<br>`NA`                                                                                        | Upper bound of the 95% Poisson confidence interval for the tuberculosis incidence among males (CIR_m) for the respective observation period. `NA`: Confidence interval was not calculated.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| CIR_f           | number  | Values:<br>`≥0`<br>Missing values:<br>`NA`, `-1`                                                               | Tuberculosis incidence per 100,000 female persons of the same nationality living in Germany. `-1` : Numbers not displayed due to small population. `NA`: No Data.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| CIR_f_lower     | number  | Missing values:<br>`NA`                                                                                        | Lower bound of the 95% Poisson confidence interval for the tuberculosis incidence among females (CIR_f) for the respective observation period. `NA`: Confidence interval was not calculated.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| CIR_f_upper     | number  | Missing values:<br>`NA`                                                                                        | Upper bound of the 95% Poisson confidence interval for the tuberculosis incidence among females (CIR_f) for the respective observation period. `NA`: Confidence interval was not calculated.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| CIR_WHO         | number  | Values:<br>`≥0`<br>Missing values:<br>`NA`                                                                     | Tuberculosis incidence per 100,000 population in the country of nationality. For period = `one`, values correspond to the official annual WHO incidence estimates (corresponds to the variable `e_inc_100k` in the [Global Tuberculosis Report](https://www.who.int/teams/global-programme-on-tuberculosis-and-lung-health/data)). For period = `five` and period = `ten`, rolling averages were calculated by the authors from the corresponding WHO annual case estimates and population data. For reuse of WHO data, please follow WHO  [terms & conditions](https://www.who.int/about/policies/publishing/data-policy/terms-and-conditions). `NA`: No Data.                                                            |
| CIR_WHO_lower   | number  | Missing values:<br>`NA`                                                                                        | Lower bound of the Uncertainty interval for the WHO estimates of tuberculosis incidence for single-year values (period = `one`). The values correspond to those reported by the WHO (corresponds to the variable `e_inc_100k_lo` in the [Global Tuberculosis Report](https://www.who.int/teams/global-programme-on-tuberculosis-and-lung-health/data)). For reuse of WHO data, please follow WHO  [terms & conditions](https://www.who.int/about/policies/publishing/data-policy/terms-and-conditions). `NA`: No Data.                                                                                                                                                                                                     |
| CIR_WHO_upper   | number  | Missing values:<br>`NA`                                                                                        | Upper bound of the Uncertainty interval for the WHO estimates of tuberculosis incidence for single-year values (period = `one`). The values correspond to those reported by the WHO (corresponds to the variable `e_inc_100k_hi` in the [Global Tuberculosis Report](https://www.who.int/teams/global-programme-on-tuberculosis-and-lung-health/data)). For reuse of WHO data, please follow WHO  [terms & conditions](https://www.who.int/about/policies/publishing/data-policy/terms-and-conditions). `NA`: No data.                                                                                                                                                                                                     |
| rr_WHO          | number  | Values:<br>`0` - `100`<br>Missing values:<br>`NA`                                                              | Estimated proportion (%) of rifampicin-resistant and multidrug-resistant tuberculosis (RR/MDR-TB) among new and relapse tuberculosis cases in the country of nationality. For period = `one`, values correspond to the official annual WHO estimates (corresponds to the variable `e_rr_pct_new` in the [Global Tuberculosis Report](https://www.who.int/teams/global-programme-on-tuberculosis-and-lung-health/data)). For period = `five` and period = `ten`, rolling averages were calculated by the authors from the corresponding annual WHO estimates. For reuse of WHO data, please follow WHO [terms & conditions](https://www.who.int/about/policies/publishing/data-policy/terms-and-conditions). `NA`: No data. |

<!-- DATA_SCHEMA_TABLE_END -->

<!-- DATA_SCHEMA_SPECIFICATION_END -->



### Formatting

The data are included in the dataset as a comma-separated .csv file. The character encoding used is UTF-8.

* Character encoding: UTF-8
* .csv delimiter: comma `,`

<!-- FOOTER_START: {"lang": "en"} -->

### Metadata

To increase findability, the provided data are described with metadata. The Metadata are distributed to the relevant platforms via GitHub Actions. There is a specific metadata file for each platform; these are stored in the metadata folder:

> [Metadaten/](https://github.com/robert-koch-institut/Tuberkulose-Inzidenzen_nach_Nationalitaet/tree/main/Metadaten/)

Versioning and DOI assignment are performed via [Zenodo.org](https://zenodo.org). The metadata prepared for import into Zenodo are stored in the [zenodo.json](https://github.com/robert-koch-institut/Tuberkulose-Inzidenzen_nach_Nationalitaet/blob/main/Metadaten/zenodo.json). Documentation of the individual metadata variables can be found at [https://developers.zenodo.org/#representation](https://developers.zenodo.org/#representation).

> [Metadaten/zenodo.json](https://github.com/robert-koch-institut/Tuberkulose-Inzidenzen_nach_Nationalitaet/blob/main/Metadaten/zenodo.json)

The zenodo.json includes the publication date and the date of the data status in the following format (example):
```
  "publication_date": "2024-06-19",
  "dates": [
    {
      "start": "2023-09-11T15:00:21+02:00",
      "end": "2023-09-11T15:00:21+02:00",
      "type": "Created",
      "description": "Date when the published data was created"
    }
  ],
```


Additionally, we describe tabular data using the [Data Package Standard](https://datapackage.org/).  
A Data Package is a structured collection of data and associated metadata that facilitates data exchange and reuse. It consists of a `datapackage.json` file that contains key information such as the included resources, their formats, and schema definitions.  

The Data Package Standard is provided by the [Open Knowledge Foundation](https://okfn.org/) and is an open format that enables a simple, machine-readable description of datasets.  

The list of data included in this repository can be found in the following file:  

> [datapackage.json](https://github.com/robert-koch-institut/Tuberkulose-Inzidenzen_nach_Nationalitaet/tree/main/datapackage.json)  

For tabular data, we additionally define a [Table Schema](https://datapackage.org/standard/table-schema/) that describes the structure of the tables, including column names, data types, and validation rules. These schema files can be found in:  

> [Metadaten/schemas/](https://github.com/robert-koch-institut/Tuberkulose-Inzidenzen_nach_Nationalitaet/tree/main/Metadaten/schemas)  



## Guidelines for reuse of the data

Open data from the RKI are available on [Zenodo.org](http://Zenodo.org/), [GitHub.com](http://GitHub.com/), [OpenCoDE](https://gitlab.opencode.de), and [Edoc.rki.de](http://Edoc.rki.de/):

- [https://zenodo.org/communities/robertkochinstitut](https://zenodo.org/communities/robertkochinstitut)
- [https://github.com/robert-koch-institut](https://github.com/robert-koch-institut)
- [https://gitlab.opencode.de/robert-koch-institut](https://gitlab.opencode.de/robert-koch-institut)
- [https://edoc.rki.de/](https://edoc.rki.de/)



### License

The "Tuberculosis incidences by nationality" dataset is licensed under the [Creative Commons Attribution 4.0 International Public License | CC-BY](https://creativecommons.org/licenses/by/4.0/deed.en).

The data provided in the dataset are freely available, with the condition of attributing the Robert Koch Institute as the source, for anyone to process and modify, create derivatives of the dataset and use them for commercial and non-commercial purposes.      
Further information about the license can be found in the [LICENSE](https://github.com/robert-koch-institut/Tuberkulose-Inzidenzen_nach_Nationalitaet/blob/main/LICENSE) or [LIZENZ](https://github.com/robert-koch-institut/Tuberkulose-Inzidenzen_nach_Nationalitaet/blob/main/LIZENZ) file of the dataset.


<!-- FOOTER_END -->
