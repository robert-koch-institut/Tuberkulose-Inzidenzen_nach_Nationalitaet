

<!-- HEADER_START: {"lang": "de"} -->


Dokumentation  

# Tuberkulose-Inzidenzen nach Nationalität

<br> 
<br> 
<br> 

**Maria Helmrich**&sup1;, **Teresa Domaszewska**&sup1;, **Barbara Hauer**&sup1;, & **Stefan Kröger**&sup1;

<br> 



&emsp;&emsp;&sup1; [Robert Koch-Institut](https://www.rki.de/) | Fachgebiet 36

<br> 

**Zitieren**  
<!-- CITATION_START: {"citation_style": "apa", "markdown_style": "plain"} -->
Helmrich, M., Domaszewska, T., Hauer, B., & Kröger, S. (2026). Tuberkulose-Inzidenzen nach Nationalität. Zenodo. [https://doi.org/10.5281/zenodo.20506159](https://doi.org/10.5281/zenodo.20506159)
<!-- CITATION_END -->


<br>

**Zusammenfassung**    
Diese Veröffentlichung stellt einen Datensatz sowie einen interaktiven Bericht zur Verfügung, der den Vergleich ermöglicht zwischen den von der Weltgesundheitsorganisation (WHO) geschätzten Tuberkulose-Inzidenzen eines Herkunftslandes und der beobachteten Inzidenz derselben Staatsangehörigkeit in Deutschland.

Der Datensatz und der interaktive Bericht wurden im Rahmen eines wissenschaftlichen Projekts erstellt und ergänzen die zugehörige Publikation, um einen explorativen Vergleich der Inzidenzen für verschiedene Staatsangehörigkeiten und Zeiträume zu ermöglichen.

<br>

**Inhaltsverzeichnis**  

<!-- TOC_START: {"heading_depth": 2} -->
  - [Informationen zu den Daten, dem Dashboard und Entstehungskontext](#informationen-zu-den-daten-dem-dashboard-und-entstehungskontext)  
  - [Aufbau und Inhalt des publizierten Datensatzes](#aufbau-und-inhalt-des-publizierten-datensatzes)  
  - [Hinweise zur Nachnutzung der Daten](#hinweise-zur-nachnutzung-der-daten)  
<!-- TOC_END -->

<br>

<!-- HEADER_END -->

## Informationen zu den Daten, dem Dashboard und Entstehungskontext  

Die AWMF S3-Leitlinie ["Tuberkuloseprävention bei neu zugewanderten Menschen (TB risk)"](https://register.awmf.org/de/leitlinien/detail/020-029) und andere Tuberkulose-Empfehlungen orientieren sich hinsichtlich der Einschätzung des Tuberkulose-Risikos nach Herkunftsland an den von der Weltgesundheitsorganisation (WHO) veröffentlichten Schätzungen der Tuberkulose-Inzidenz in den Herkunftsländern.

D laut S3-Leitlinie, sofern verfügbar, auch nationale Daten im Zielland berücksichtigt werden sollten, wurden die Tuberkulose-Inzidenzen bei in Deutschland lebenden Menschen mit der entsprechenden Staatsangehörigkeit berechnet (crude incidence rate/CIR). Diese weichen teilweise von den Inzidenz-Schätzungen der WHO ab. 

Der Datensatz wurde erstellt, um diese Unterschiede systematisch darzustellen und wissenschaftlich auszuwerten:

> [Tuberkulose-Inzidenz_Nationalitaet.csv](https://github.com/robert-koch-institut/Tuberkulose-Inzidenzen_nach_Herkunftsland/blob/main/Tuberkulose-Inzidenz_Nationalitaet.csv)


Zusammen mit dem Datensatz wurde der interaktive Bericht [Tuberkulose-Inzidenzen nach Nationalität](https://robert-koch-institut.github.io/Tuberkulose-Inzidenzen_nach_Herkunftsland) veröffentlicht:

> [&#x1F310; Bericht Tuberkulose-Inzidenzen nach Nationalität](https://robert-koch-institut.github.io/Tuberkulose-Inzidenzen_nach_Herkunftsland)

Der Bericht ermöglicht die Auswahl von

* Nationalität (als Surrogat für das Herkunftsland),
* Kalenderjahr und
* Aggregationszeitraum (ein Jahr, gleitendes Fünfjahresmittel oder gleitendes Zehnjahresmittel).

Für jede Auswahl werden dargestellt:

* geschätzte TB-Inzidenz des Herkunftslandes (gemäß WHO-Bericht),
* beobachtete TB-Inzidenz bei Personen derselben Staatsangehörigkeit in Deutschland,
* geschlechtsspezifische Inzidenzen sowie
* der zeitliche Verlauf der WHO-Schätzungen und der beobachteten Inzidenzen in Deutschland.

Der Bericht dient ausschließlich der explorativen Visualisierung der veröffentlichten Inzidenzschätzungen. Die dargestellten Werte stellen keine individuellen Risikoschätzungen dar. Auf die Angabe der jeweiligen Unsicherheitsintervalle (95% Konfidenzintervalle) wurde zugunsten der Verständlichkeit und Anwendbarkeit verzichtet. Diese sind im zugehörigen Datensatz enthalten.  

> Häcker B, Lange B, Hauer B, Bickel M, Bozorgmehr K, Brehm TT, et al. S3 Leitlinie: Tuberkuloseprävention bei neu zugewanderten Menschen (TB-Risk). 2025. https://register.awmf.org/de/leitlinien/detail/020-029 


### Administrative und organisatorische Angaben  

Die zugrunde liegenden Daten basieren auf den Tuberkulose-Meldedaten gemäß Infektionsschutzgesetz (IfSG), Bevölkerungsdaten des Statistischen Bundesamtes (DESTATIS) sowie den von der WHO veröffentlichten Schätzungen der Tuberkulose-Inzidenz. Die Aufbereitung der Daten, die Berechnung der Inzidenzen sowie die Entwicklung des interaktiven Berichts erfolgten im [Fachgebiet 36 | Respiratorisch übertragbare Erkrankungen](https://www.rki.de/fg36) des RKI.

Die Aufbereitung und Veröffentlichung des interaktiven Berichts erfolgt durch das Fachgebiet [MF 2 | Fachdaten-Kompentenzzentrum](https://www.rki.de/mf2).

Die Veröffentlichung der validierten und aufbereiteten Daten, die Kuration sowie das Qualitätsmanagement der Metadaten erfolgt durch das [Fachgebiet MF 4 | Fach- und Forschungsdatenmanagement](https://www.rki.de/mf4). Fragen zum Datenmanagement können an das Open Data-Team des Fachgebiets MF4 gerichtet werden [OpenData@rki.de](mailto:OpenData@rki.de).



### Datenerhebung und Datenauswertung

Die Berechnung der Inzidenzen basiert auf folgenden Datenquellen:

* Tuberkulose-Meldedaten gemäß Infektionsschutzgesetz (Robert Koch-Institut, Datenstand 01.03.2026)
* Bevölkerungsdaten des Statistischen Bundesamtes (DESTATIS, [Tabelle 12521-0002](https://genesis.destatis.de/datenbank/online/url/acf6e6af), heruntergeladen am 18.11.2026)
* WHO [Global tuberculosis report](https://www.who.int/teams/global-programme-on-tuberculosis-and-lung-health/data) (heruntergeladen am 18.11.2026)

Die Inzidenzen wurden berechnet als

$$ Inzidenz = \frac{\text{Anzahl TB-Fälle}_{\text{ in Deutschland, Staatsangehörigkeit X}}}{\text{Bevölkerung}_{\text{ in Deutschland, Staatsangehörigkeit X}}} \times 100\,000. $$

Die Inzidenzberechnungen für Deutschland erfolgten getrennt nach der jeweiligen Staatsangehörigkeit.

Zusätzlich wurden gleitende Mittelwerte über einen Zeitraum von fünf bzw. zehn Jahren berechnet.

Die jährlichen WHO-Inzidenzen (`CIR_WHO`) und MDR/RR-TB-Raten (`rr_WHO`) entsprechen den Schätzungen der WHO. Die 5- und 10-Jahres-Werte wurden von den Autoren als gleitende Mittelwerte auf Grundlage der entsprechenden jährlichen WHO-Schätzungen berechnet. Analog dazu wurden die 5- und 10-Jahres-Werte der Inzidenz bei Personen derselben Staatsangehörigkeit in Deutschland (`CIR_total`, `CIR_m` und `CIR_f`) als gleitende Mittelwerte auf Basis der zugrunde liegenden jährlichen Meldedaten berechnet.

Weitere Informationen sind in der dazugehörigen [Publikation](https://doi.org/10.1016/j.jinf.2026.106914) zu finden. 

Konfidenzintervalle: 

Für die für Deutschland berechneten Inzidenzen wurden auf Basis der Poisson-Verteilung 95%-Konfidenzintervalle berechnet. Für die 5- und 10-Jahres-Werte wurden die über den jeweiligen Zeitraum  gemittelten Fallzahlen und Bevölkerungszahlen herangezogen. 

Für die WHO-Werte werden die, im [Global Tuberculosis Report](https://www.who.int/teams/global-programme-on-tuberculosis-and-lung-health/data) ausgewiesenen geschätzten einjahres Unsicherheitsintervalle bereitgestellt. Die Berechnung der Unsicherheitsintervalle wird im [Technical Appendix](https://cdn.who.int/media/docs/default-source/hq-tuberculosis/technical-appendix-global-tuberculosis-report-2026.pdf?sfvrsn=ff78e7ba_7) des genannten Berichts beschrieben. 

#### Limitationen und Einordnung des Datensatzes
Die dargestellten Inzidenzen stellen populationsbezogene Kennzahlen dar und erlauben keine Aussagen zum individuellen Erkrankungsrisiko.

Der veröffentlichte Datensatz enthält nicht die zugrunde liegenden Fallzahlen oder Bevölkerungsgrößen. Inzidenzen für Staatsangehörigkeits-Jahr-Kombinationen mit einer zugrunde liegenden Bevölkerungsgröße von weniger als 1.000 Personen werden nicht veröffentlicht und sind im Datensatz als fehlende Werte (`-1`) hinterlegt. Die zugehörigen Statusvariablen kennzeichnen diese Werte als "suppressed". Für geschlechtsspezifische Inzidenzen wird der Schwellenwert jeweils auf die entsprechende geschlechtsspezifische Bevölkerungsgröße angewendet. Für die Berechnung der 5- und 10-Jahres-Mittelwerte wird die durchschnittliche Bevölkerungsgröße zugrunde gelegt. 

## Aufbau und Inhalt des publizierten Datensatzes

Der Datensatz umfasst Beobachtungen für verschiedene Kalenderjahre und Staatsangehörigkeiten.

Die Veröffentlichung umfasst:

* den Datensatz mit den berechneten Tuberkulose-Inzidenzen nach Staatsangehörigkeit und Kalenderjahr
* die Datensatzdokumentation in deutscher und englischer Sprache
* die Lizenzdatei mit den Nutzungsbedingungen des Datensatzes

Zur Verbesserung der Interpretierbarkeit der veröffentlichten Inzidenzschätzungen werden Inzidenzen für Staatsangehörigkeits-Jahr-Kombinationen mit einer zugrunde liegenden Bevölkerungsgröße von weniger als 1.000 Personen nicht veröffentlicht. Bei kleinen Bevölkerungsgruppen können bereits einzelne Tuberkulosefälle zu starken zufälligen Schwankungen der berechneten Inzidenz führen. Entsprechende Werte sind im Datensatz mit `-1` gekennzeichnet. Die zugehörigen Statusvariablen kennzeichnen diese Werte als "suppressed".


### Berechneten Tuberkulose-Inzidenzen nach Staatsangehörigkeit und Kalenderjahr

Die Daten der Tuberkuloseinzidenzen nach Staatsangehörigkeit und Kalenderjahr sind nach folgenden Merkmalen differenziert:
* Zeitlich nach Jahr und Aggregationszeitraum
* Land der Staatsangehörigkeit
* Inzidenz in Deutschland, gesamt und nach Geschlecht
* WHO-Inzidenz und geschätzter Anteil der Multidrug-/Rifampicin-(MDR/RR)resistenten Tuberkulose im Herkunftsland


#### Variablen und Variablenausprägungen
<!-- DATA_SCHEMA_SPECIFICATION_START: {"id": "Tuberkulose-Inzidenz_Nationalitaet", "lang": "de"} -->

Die Datei [Tuberkulose-Inzidenz_Nationalitaet.csv](https://github.com/robert-koch-institut/Tuberkulose-Inzidenzen_nach_Nationalitaet/blob/main/Tuberkulose-Inzidenz_Nationalitaet.csv) enthält die in der folgenden Tabelle abgebildeten Variablen und deren Ausprägungen. Ein maschinenlesbares Datenschema ist im [Data Package Standard](https://datapackage.org/) in [tableschema_Tuberkulose-Inzidenz_Nationalitaet.json](https://github.com/robert-koch-institut/Tuberkulose-Inzidenzen_nach_Nationalitaet/blob/main/Metadaten/schemas/tableschema_Tuberkulose-Inzidenz_Nationalitaet.json) hinterlegt:

<!-- DATA_SCHEMA_TABLE_START -->
| Variable        | Typ     | Ausprägungen                                                                                                  | Beschreibung                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|:----------------|:--------|:--------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| year            | integer | Werte:<br>`≥2013`                                                                                             | Meldejahr bzw. Endjahr der dargestellten Inzidenz bzw. des gleitenden Mittelwerts (z. B. bezieht sich Year = 2024 bei period = `five` auf den Zeitraum 2020–2024).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| period          | string  | Werte:<br>`five`, `one`, `ten`                                                                                | Aggregationszeitraum der Inzidenzschätzung. Mögliche Werte sind `one` (Einjahreswert), `five` (5-Jahres-Mittelwert) und `ten` (10-Jahres-Mittelwert).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| country_de      | string  | Werte:<br>`Afghanistan`, `Albanien`, `Algerien`, `Andorra`, `Angola`, `Antigua und Barbuda`, `Argentinien`, … | Staatsangehörigkeit (deutsche Bezeichnung).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| country_en      | string  | Werte:<br>`Afghanistan`, `Albania`, `Algeria`, `Andorra`, `Angola`, `Antigua & Barbuda`, `Argentina`, …       | Staatsangehörigkeit (englische Bezeichnung gemäß WHO).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| CIR_total       | number  | Werte:<br>`≥0`<br>Fehlende Werte:<br>`NA`, `-1`                                                               | Tuberkulose-Inzidenz pro 100.000 Personen derselben Staatsangehörigkeit in Deutschland (Gesamtbevölkerung). `-1` : Zahlen ausgeblendet aufgrund kleiner Population (<1000). `NA`: Keine Daten.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| CIR_total_lower | number  | Fehlende Werte:<br>`NA`                                                                                       | Untere Grenze des 95%-Poisson-Konfidenzintervalls der Tuberkulose-Inzidenz (CIR_total) für den jeweiligen Betrachtungszeitraum. `NA`: Konfidenzintervall wurde nicht berechnet.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| CIR_total_upper | number  | Fehlende Werte:<br>`NA`                                                                                       | Obere Grenze des 95%-Poisson-Konfidenzintervalls der Tuberkulose-Inzidenz (CIR_total) für den jeweiligen Betrachtungszeitraum. `NA`: Konfidenzintervall wurde nicht berechnet.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| CIR_m           | number  | Werte:<br>`≥0`<br>Fehlende Werte:<br>`NA`, `-1`                                                               | Tuberkulose-Inzidenz pro 100.000 männliche Personen derselben Staatsangehörigkeit in Deutschland. `-1` : Zahlen ausgeblendet aufgrund kleiner Population (<1000). `NA`: Keine Daten.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| CIR_m_lower     | number  | Fehlende Werte:<br>`NA`                                                                                       | Untere Grenze des 95%-Poisson-Konfidenzintervalls der Tuberkulose-Inzidenz bei männlichen Personen (CIR_m) für den jeweiligen Betrachtungszeitraum. `NA`: Konfidenzintervall wurde nicht berechnet.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| CIR_m_upper     | number  | Fehlende Werte:<br>`NA`                                                                                       | Obere Grenze des 95%-Poisson-Konfidenzintervalls der Tuberkulose-Inzidenz bei männlichen Personen (CIR_m) für den jeweiligen Betrachtungszeitraum. `NA`: Konfidenzintervall wurde nicht berechnet.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| CIR_f           | number  | Werte:<br>`≥0`<br>Fehlende Werte:<br>`NA`, `-1`                                                               | Tuberkulose-Inzidenz pro 100.000 weibliche Personen derselben Staatsangehörigkeit in Deutschland. `-1` : Zahlen ausgeblendet aufgrund kleiner Population (<1000). `NA`: Keine Daten.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| CIR_f_lower     | number  | Fehlende Werte:<br>`NA`                                                                                       | Untere Grenze des 95%-Poisson-Konfidenzintervalls der Tuberkulose-Inzidenz bei weiblichen Personen (CIR_f) für den jeweiligen Betrachtungszeitraum. `NA`: Konfidenzintervall wurde nicht berechnet.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| CIR_f_upper     | number  | Fehlende Werte:<br>`NA`                                                                                       | Obere Grenze des 95%-Poisson-Konfidenzintervalls der Tuberkulose-Inzidenz bei weiblichen Personen (CIR_f) für den jeweiligen Betrachtungszeitraum. `NA`: Konfidenzintervall wurde nicht berechnet.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| CIR_WHO         | number  | Werte:<br>`≥0`<br>Fehlende Werte:<br>`NA`                                                                     | Tuberkulose-Inzidenz pro 100.000 Einwohner im Herkunftsland der jeweiligen Staatsangehörigkeit. Für period = `one` entsprechen die Werte den offiziellen jährlichen WHO-Inzidenzschätzungen (entspricht der Variable `e_inc_100k` im [Global Tuberculosis Report](https://www.who.int/teams/global-programme-on-tuberculosis-and-lung-health/data)). Für period = `five` und period = `ten` wurden gleitende Mittelwerte von den Autoren auf Basis der entsprechenden jährlichen WHO-Fallschätzungen und Bevölkerungsdaten berechnet. Für die Weiterverwendung von WHO-Daten beachten Sie bitte die [Nutzungsbedingungen](https://www.who.int/about/policies/publishing/data-policy/terms-and-conditions) der WHO. `NA`: Keine Daten.                                                        |
| CIR_WHO_lower   | number  | Fehlende Werte:<br>`NA`                                                                                       | Untere Grenze des Unsicherheitsintervals der WHO-Inzidenz-Schätzungen für die die Einjahreswerte (period = `one`). Entsprechen der Angaben der WHO (entspricht der Variable `e_inc_100k_lo` im [Global Tuberculosis Report](https://www.who.int/teams/global-programme-on-tuberculosis-and-lung-health/data)). Für die Weiterverwendung von WHO-Daten beachten Sie bitte die [Nutzungsbedingungen](https://www.who.int/about/policies/publishing/data-policy/terms-and-conditions) der WHO. `NA`: Keine Daten.                                                                                                                                                                                                                                                                               |
| CIR_WHO_upper   | number  | Fehlende Werte:<br>`NA`                                                                                       | Obere Grenze des Unsicherheitsintervals der WHO-Inzidenz-Schätzungen für die die Einjahreswerte (period = `one`). Entsprechen der Angaben der WHO (entspricht der Variable `e_inc_100k_hi` im [Global Tuberculosis Report](https://www.who.int/teams/global-programme-on-tuberculosis-and-lung-health/data)). Für die Weiterverwendung von WHO-Daten beachten Sie bitte die [Nutzungsbedingungen](https://www.who.int/about/policies/publishing/data-policy/terms-and-conditions) der WHO. `NA`: Keine Daten.                                                                                                                                                                                                                                                                                |
| rr_WHO          | number  | Werte:<br>`0` - `100`<br>Fehlende Werte:<br>`NA`                                                              | Geschätzter Anteil (%) der Rifampicin-/Multidrug-resistenten Tuberkulose (RR/MDR-TB) unter neuen und rezidivierenden Tuberkulosefällen im Herkunftsland der jeweiligen Staatsangehörigkeit. Für period = `one` entsprechen die Werte den offiziellen jährlichen WHO-Schätzungen  (entspricht der Variable `e_rr_pct_new` im [Global Tuberculosis Report](https://www.who.int/teams/global-programme-on-tuberculosis-and-lung-health/data)). Für period = `five` und period = `ten` wurden gleitende Mittelwerte von den Autoren aus den entsprechenden jährlichen WHO-Schätzungen berechnet. Für die Weiterverwendung von WHO-Daten beachten Sie bitte die [Nutzungsbedingungen](https://www.who.int/about/policies/publishing/data-policy/terms-and-conditions) der WHO. `NA`: Keine Daten. |

<!-- DATA_SCHEMA_TABLE_END -->

<!-- DATA_SCHEMA_SPECIFICATION_END -->



### Formatierung

Die Daten sind im Datensatz als kommaseparierte .csv-Datei enthalten. Der verwendete Zeichensatz ist UTF-8.  

* Zeichensatz: UTF-8  
* csv-Trennzeichen: Tab `,`  



<!-- FOOTER_START: {"lang": "de"} -->

### Metadaten  

Zur Erhöhung der Auffindbarkeit sind die bereitgestellten Daten mit Metadaten beschrieben. Über GitHub Actions werden Metadaten an die entsprechenden Plattformen verteilt. Für jede Plattform existiert eine spezifische Metadatendatei, diese sind im Metadatenordner hinterlegt:  

> [Metadaten/](https://github.com/robert-koch-institut/Tuberkulose-Inzidenzen_nach_Nationalitaet/tree/main/Metadaten/) 

Versionierung und DOI-Vergabe erfolgen über [Zenodo.org](https://zenodo.org). Die für den Import in Zenodo bereitgestellten Metadaten sind in der [zenodo.json](https://github.com/robert-koch-institut/Tuberkulose-Inzidenzen_nach_Nationalitaet/blob/main/Metadaten/zenodo.json) hinterlegt. Die Dokumentation der einzelnen Metadatenvariablen ist unter [https://developers.zenodo.org/#representation](https://developers.zenodo.org/#representation) nachlesbar.
 
> [Metadaten/zenodo.json](https://github.com/robert-koch-institut/Tuberkulose-Inzidenzen_nach_Nationalitaet/blob/main/Metadaten/zenodo.json)  

In der zenodo.json ist neben dem Publikationsdatum (`"publication_date"`) auch der Datenstand in folgendem Format enthalten (Beispiel):  

```
  "dates": [
    {
      "start": "2023-09-11T15:00:21+02:00",
      "end": "2023-09-11T15:00:21+02:00",
      "type": "Created",
      "description": "Date when the published data was created"
    }
  ],
```    


Zusätzlich beschreiben wir tabellarische Daten mithilfe des [Data Package Standards](https://datapackage.org/).
Ein Data Package ist eine strukturierte Sammlung von Daten und zugehörigen Metadaten, die den Austausch und die Wiederverwendung von Daten erleichtert. Es besteht aus einer datapackage.json-Datei, die zentrale Informationen wie die enthaltenen Ressourcen, ihre Formate und Schema-Definitionen beschreibt.

Der Data Package Standard wird von der [Open Knowledge Foundation](https://okfn.org/) bereitgestellt und ist ein offenes Format, das eine einfache, maschinenlesbare Beschreibung von Datensätzen ermöglicht.

Die Liste der in diesem Repository enthaltenen Daten ist in folgender Datei hinterlegt:

> [datapackage.json](https://github.com/robert-koch-institut/Tuberkulose-Inzidenzen_nach_Nationalitaet/tree/main/datapackage.json)

Für tabellarische Daten definieren wir zusätzlich ein [Table Schema](https://datapackage.org/standard/table-schema/), das die Struktur der Tabellen beschreibt, einschließlich Spaltennamen, Datentypen und Validierungsregeln. Diese Schema-Dateien finden sich unter:

> [Metadaten/schemas/](https://github.com/robert-koch-institut/Tuberkulose-Inzidenzen_nach_Nationalitaet/tree/main/Metadaten/schemas) 



## Hinweise zur Nachnutzung der Daten  

Offene Forschungsdaten des RKI werden auf [Zenodo.org](http://Zenodo.org/), [GitHub.com](http://GitHub.com/), [OpenCoDE](https://gitlab.opencode.de) und [Edoc.rki.de](http://Edoc.rki.de/) bereitgestellt:  

- [https://zenodo.org/communities/robertkochinstitut](https://zenodo.org/communities/robertkochinstitut)  
- [https://github.com/robert-koch-institut](https://github.com/robert-koch-institut)  
- [https://gitlab.opencode.de/robert-koch-institut](https://gitlab.opencode.de/robert-koch-institut)  
- [https://edoc.rki.de/](https://edoc.rki.de/) 



### Lizenz  

Der Datensatz "Tuberkulose-Inzidenzen nach Nationalität" ist lizenziert unter der [Creative Commons Namensnennung 4.0 International Public License | CC-BY 4.0 International](https://creativecommons.org/licenses/by/4.0/deed.de).  

Die im Datensatz bereitgestellten Daten sind, unter Bedingung der Namensnennung des Robert Koch-Instituts als Quelle, frei verfügbar. Das bedeutet, dass jede Person das Recht hat, die Daten zu verarbeiten und zu verändern, Derivate des Datensatzes zu erstellen und sie für kommerzielle und nicht kommerzielle Zwecke zu nutzen. Weitere Informationen zur Lizenz finden sich in der [LICENSE](https://github.com/robert-koch-institut/Tuberkulose-Inzidenzen_nach_Nationalitaet/blob/main/LICENSE)- bzw. [LIZENZ](https://github.com/robert-koch-institut/Tuberkulose-Inzidenzen_nach_Nationalitaet/blob/main/LIZENZ)-Datei des Datensatzes.  
<!-- FOOTER_END -->
