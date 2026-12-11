# ms274_JWS_Project

## Remote Sensing of Environmental Variability and Its Implications for Juvenile White Shark (JWS) Habitat Availability in Monterey Bay, California

- **Authors:** Anthony R. McGinnis and Mike Wood (co-equal first authors)
- **Affiliations:** California State University, Monterey Bay; Moss Landing Marine Laboratories; San José State University
- **Course:** MS 274 - Remote Sensing | Fall 2026
- **Study period:** May 22-November 11, 2026 (174 calendar days)
- **Study site:** New Brighton Beach, northern Monterey Bay, California
- **Status:** Final course submission completed.

This repository documents the integration of remotely sensed and model-based environmental datasets with in-situ passive acoustic telemetry to investigate seasonal juvenile white shark (*Carcharodon carcharias*) detection activity. The project contributes to a broader graduate thesis investigating habitat functionality at an emerging northern range boundary.

## Abstract

The recent northward expansion of juvenile white sharks (JWS) into Monterey Bay provides an opportunity to investigate seasonal habitat availability within a historically cooler coastal environment. This project examined sea surface temperature (SST), sea surface temperature anomaly (SSTA), and chlorophyll-a (Chl-a) alongside acoustic detection records from a nearshore Vemco Positioning System (VPS) array during the 2026 field season, in which 15 JWS were externally tagged. Monthly mean SST increased from 14.00 °C in May to 18.87 °C in November, while mean SSTA reached 5.20 °C in November. Detection activity peaked in September, with 321,312 detections from 12 individuals. Monthly simple linear regressions showed negative relationships with SST and SSTA and a positive relationship with Chl-a; none were statistically significant. These preliminary findings suggest that increasing surface temperature alone may not explain seasonal detection activity and establish a workflow for future investigations of habitat use.

**Keywords:** Acoustic telemetry; *Carcharodon carcharias*; remote sensing; acoustic array; sea surface temperature; chlorophyll-a; range expansion; Monterey Bay.

---

## 1. Introduction

### 1.1 Background and ecological significance

- Climate-driven ocean warming and marine heatwaves can alter marine predator distributions and thermal habitat availability.
- JWS have expanded northward from their historical southern California nursery range into Monterey Bay (Tanaka et al., 2021).
- Seasonal upwelling and localized warm-water retention within the northern Monterey Bay upwelling shadow create a heterogeneous coastal environment (Ryan et al., 2010; Woodson et al., 2009; Trautman & Walter, 2021).
- Environmental observations and acoustic telemetry provide complementary information about seasonal oceanographic conditions and tagged animal occurrence.

### 1.2 Research objectives

1. Characterize spatial and temporal variability in SST, SSTA, and Chl-a throughout the 2026 acoustic deployment period.
2. Integrate daily environmental observations with acoustic detections to examine temporal patterns in JWS detection activity.
3. Examine relationships between monthly environmental conditions and mean daily JWS detection activity.

### 1.3 Hypothesis

JWS detection activity is expected to increase with warmer surface conditions and higher Chl-a concentrations, reflecting the potential influence of thermal habitat availability and biological productivity.

### 1.4 Connection to graduate thesis research

The broader thesis compares habitat functionality and thermal dynamics at New Brighton Beach in Monterey Bay and the historical aggregation site in Carpinteria, Santa Barbara. The present course project analyzes Monterey Bay only; Carpinteria provides geographic and ecological context rather than a second analytical site.

---

## 2. Data and Methods

### 2.1 Study area

New Brighton Beach is located along the northeastern coastline of Monterey Bay within the California Current Large Marine Ecosystem. Environmental data were acquired and spatially subset using the following geographic domains:

| Domain | Latitude | Longitude |
| --- | --- | --- |
| Broad environmental acquisition | 35.50–38.00° N | 123.50–121.00° W |
| Monterey Bay regional maps | 36.55–37.12° N | 122.35–121.65° W |
| New Brighton Beach sampling region | 36.88–37.00° N | 122.00–121.80° W |

The sampling region characterizes surface conditions surrounding the VPS array, not the exact array footprint.

### 2.2 Environmental data acquisition

Daily environmental observations span May 22–November 11, 2026.

| Variable | Data product | Spatial resolution | Temporal resolution | Units |
| --- | --- | --- | --- | --- |
| SST | JPL MUR SST analysis via NOAA ERDDAP | 0.01° (~1 km) | Daily | °C |
| SSTA | JPL MUR SST v4.1 daily anomaly via NOAA ERDDAP | 0.01° (~1 km) | Daily | °C |
| Chl-a | Copernicus Marine Global Ocean Biogeochemistry Analysis and Forecast | 0.25° | Daily | mg/m³ |

**Data portals:** [NOAA ERDDAP](https://upwell.pfeg.noaa.gov/erddap/) · [Copernicus Marine](https://marine.copernicus.eu/)

#### 2.2.1 Sea surface temperature

The MUR analysis combines satellite and available in-situ observations to estimate absolute surface thermal conditions (Chin et al., 2017).

#### 2.2.2 Sea surface temperature anomaly

SSTA represents departures from climatological reference temperatures. Positive anomalies indicate warmer-than-expected conditions, but are not independently classified as marine heatwaves without appropriate percentile and duration criteria (Hobday et al., 2016).

#### 2.2.3 Chlorophyll-a concentration

The Copernicus model-based product provides estimates of regional surface phytoplankton biomass. Chl-a is not a direct measure of primary production, shark prey abundance, or prey availability.

### 2.3 Spatial and temporal processing of environmental sampling

- Extract daily environmental fields from NetCDF files and geographically subset the data.
- Calculate daily spatial means independently for each variable using valid grid cells at its native resolution.
- Calculate monthly environmental means from daily spatial means within each calendar month.
- Generate regional maps and daily environmental time series.

For a variable X, the daily spatial mean is the sum of valid grid-cell values divided by the number of valid cells for that day. The coarse Chl-a grid limits interpretation at the scale of the VPS array.

### 2.4 In-situ acoustic telemetry

- Innovasea NexTrak R1 receivers deployed in a nearshore VPS array.
- Fifteen JWS externally tagged with Innovasea V13P pressure-sensing transmitters.
- Acoustic timestamps standardized to Pacific Time.
- Daily detection counts aggregated across included receiver stations, alongside unique individuals and receiver-station counts.
- Detection counts treated as an index of acoustic detection activity, not direct abundance, residency, or habitat selection.

### 2.5 Integrating environmental and acoustic data

Daily environmental means were matched to acoustic detection summaries by calendar date. Days without corresponding acoustic records were retained as missing rather than assigned zero detections because monitoring coverage and transmitter availability were not independently verified.

Monthly summaries included total detections, mean detections per detection day, unique JWS detected, and days with recorded detections. May and November represent partial calendar months.

### 2.6 Statistical analyses

Daily environmental time series were overlaid with acoustic detection counts. Separate simple linear regressions compared monthly mean SST, SSTA, and Chl-a with mean daily detections on days with recorded detections. May and July were excluded from regressions because they had no recorded JWS detections, leaving five monthly observations (n = 5). Results are exploratory and evaluated at α = 0.05.

### 2.7 Data visualization and reproducibility

The project uses Python and JupyterLab for environmental acquisition, processing, visualization, and statistical analysis, with QGIS for geographic visualization. The workflow uses NumPy, Matplotlib, netCDF4, Cartopy, Copernicus Marine, and MoviePy. The accompanying notebook is an exploratory research workflow with local file paths and may require the paths and Copernicus Marine authentication to be configured for reuse.

---

## 3. Results

### 3.1 Seasonal environmental variability

- Monthly mean SST increased from 14.00 °C in May to 18.87 °C in November.
- Monthly mean SSTA remained positive, reaching a minimum of 1.29 °C in September and a maximum of 5.20 °C in November.
- Monthly mean Chl-a declined from 2.84 mg/m³ in May to 0.30 mg/m³ in November (approximately 89%).

### 3.2 Monthly environmental conditions and JWS detections

| Month | SST (°C) | SSTA (°C) | Chl-a (mg/m³) | Total detections | Mean detections/day* | Unique JWS | Detection days |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| May | 14.00 | 1.92 | 2.84 | — | — | — | — |
| June | 15.37 | 2.44 | 1.81 | 36,804 | 2,453.60 | 3 | 15 |
| July | 16.35 | 2.09 | 1.98 | — | — | — | — |
| August | 16.88 | 1.76 | 1.52 | 150,356 | 6,537.22 | 10 | 23 |
| September | 16.40 | 1.29 | 1.99 | 321,312 | 10,710.40 | 12 | 30 |
| October | 18.06 | 3.82 | 0.69 | 152,231 | 4,910.68 | 12 | 31 |
| November | 18.87 | 5.20 | 0.30 | 3,407 | 309.73 | 10 | 11 |

*Mean detections per day with recorded detections. Dashes indicate periods without recorded detections, not confirmed shark absence. Values follow manuscript Table 1.*

A total of **664,110 acoustic detections** were recorded. September accounted for approximately 48.4% of all detections. Detection activity subsequently declined despite increasing SST and SSTA during October and November.

### 3.3 Temporal integration of environmental and acoustic observations

The daily time series show increased detection activity during August and September under moderate surface temperatures. Several periods of elevated Chl-a coincided with increased detections, while both Chl-a and detection activity declined after September. The highest monthly Chl-a occurred in May, when no detections were recorded.

### 3.4 Monthly environmental relationships with JWS detection activity

| Predictor | Direction | R² | p-value | Significant at α = 0.05? |
| --- | --- | ---: | ---: | --- |
| SST | Negative | 0.144 | 0.528 | No |
| SSTA | Negative | 0.656 | 0.097 | No |
| Chl-a | Positive | 0.439 | 0.223 | No |

SSTA exhibited the strongest linear association among the three variables, but none of the regressions were statistically significant. The small sample size (n = 5) limits inference.

---

## 4. Discussion

### 4.1 Thermal habitat availability and seasonal occurrence

Regional warming may facilitate northward range expansion without independently determining local seasonal occurrence. Detection activity peaked before the warmest surface conditions, contrary to the initial thermal hypothesis. This does not establish a preference for cooler waters or demonstrate that positive anomalies reduce habitat suitability.

### 4.2 Biological variability and potential bottom-up processes

The positive Chl-a association is consistent in direction with the initial hypothesis but remains statistically inconclusive. Upwelling, nutrient availability, and water retention may influence coastal food webs. Direct prey observations would be required to assess prey-mediated habitat use.

### 4.3 Methodological limitations

- Environmental grid resolution limits characterization of fine-scale habitat heterogeneity, especially for the 0.25° Chl-a product.
- Surface observations do not resolve vertical thermal gradients experienced by individual sharks.
- Acoustic detections depend on tagged animal availability, transmission intervals, receiver coverage, detection efficiency, and possible recordings of the same transmission at multiple stations.
- Missing acoustic records cannot establish animal absence.
- Five monthly regression observations and shared seasonal trends limit statistical power and causal interpretation.

### 4.4 Future research applications

Future work will consider individual residency and movement metrics, in-situ vertical temperature observations, higher-resolution ocean color and prey observations, longer monitoring periods, and nonlinear or individual-level models. Comparison with Carpinteria may help evaluate differences between established and emerging aggregation habitats. Establishing nursery functionality requires evidence beyond seasonal detection activity (Heupel et al., 2007).

---

## 5. Conclusion

Integrating remotely sensed and model-based environmental data with passive acoustic telemetry revealed seasonal patterns in JWS detection activity that were not explained by increasing surface temperatures alone. The negative SST and SSTA relationships and positive Chl-a relationship were statistically inconclusive. The project establishes a preliminary analytical framework for future investigations of fine-scale habitat use and functionality in northern Monterey Bay.

---

## Project files and figures

| Repository item | Description |
| --- | --- |
| [McGinnis-Hw11🦈.ipynb](McGinnis-Hw11🦈.ipynb) | Python/Jupyter analysis notebook. |
| [McGinnis_Monterey_Bay_CHLA_Timeseries.png](McGinnis_Monterey_Bay_CHLA_Timeseries.png) | Chlorophyll-a time series output. |
| [Project Image #1.jpg](Draft%20project%20figures%20🦈/Project%20Image%20%231.jpg) | Draft study-area or project map. |
| [Project Image #2.png](Draft%20project%20figures%20🦈/Project%20Image%20%232.png) | Draft project figure. |
| [Project Image:animation #3.mp4](Draft%20project%20figures%20🦈/Project%20Image%3Aanimation%20%233.mp4) | Chlorophyll-a environmental animation. |

The numbered manuscript figures, Table 1, and repository outputs remain available for verification in the notebook and project figure directory.

## Author Contributions

Anthony R. McGinnis designed the experiment, conducted the analysis, produced the figures, and wrote the first draft. Mike Wood edited the manuscript and contributed to analytical methods.

## Acknowledgements

The authors thank the Ocean Tracking Network and Northeastern Pacific Acoustic Telemetry network for acoustic telemetry infrastructure and the CSULB Shark Lab, NOAA CCME, Coral Maya Conservation, COAST, and Myers Trust for project support.

## Conflict of Interest

The authors declare no conflict of interest.

## Data Accessibility

Project repository: [Vibants/ms274_JWS_Project](https://github.com/Vibants/ms274_JWS_Project).

Environmental source datasets are publicly accessible through the NOAA ERDDAP and Copernicus Marine portals listed above. Acoustic telemetry data are restricted by project permissions and are not included in this repository. A publication-associated data release with a DOI is planned following paper acceptance; no DOI is claimed at present.

## References

- Anderson, James M., et al. “Interannual Nearshore Habitat Use of Young of the Year White Sharks Off Southern California.” Frontiers in Marine Science, vol. 8, Mar. 2021. Frontiers, https://doi.org/10.3389/fmars.2021.645142.
- Appert, C., et al. “Use, Misuse, and Ambiguity of Indices of Residence in Acoustic Telemetry Studies.” Marine Ecology Progress Series, vol. 714, July 2023, pp. 27–44. DOI.org (Crossref), https://doi.org/10.3354/meps14300.
- Bernal, Diego, et al. “Mammal-like Muscles Power Swimming in a Cold-Water Shark.” Nature, vol. 437, no. 7063, Oct. 2005, pp. 1349–52. www.nature.com, https://doi.org/10.1038/nature04007.
- Block, B. A., et al. “Tracking Apex Marine Predator Movements in a Dynamic Ocean.” Nature, vol. 475, no. 7354, July 2011, pp. 86–90. DOI.org (Crossref), https://doi.org/10.1038/nature10082.
- Chin, Toshio Michael, et al. “A Multi-Scale High-Resolution Analysis of Global Sea Surface Temperature.” Remote Sensing of Environment, vol. 200, Oct. 2017, pp. 154–69. DOI.org (Crossref), https://doi.org/10.1016/j.rse.2017.07.029.
- Freedman, Ryan M., et al. “Evidence of Increasing Juvenile White Sharks’ (Carcharodon Carcharias) Habitat Use at the Northern Channel Islands.” Journal of Fish Biology, vol. 103, no. 5, 2023, pp. 1226–31. Wiley Online Library, https://doi.org/10.1111/jfb.15503.
- Hazen, Elliott, et al. “Predicted Habitat Shifts of Pacific Top Predators in a Changing Climate.” Nature Climate Change, vol. 3, Sept. 2012. ResearchGate, https://doi.org/10.1038/nclimate1686.
- Hobday, Alistair J., et al. “A Hierarchical Approach to Defining Marine Heatwaves.” Progress in Oceanography, vol. 141, Feb. 2016, pp. 227–38. DOI.org (Crossref), https://doi.org/10.1016/j.pocean.2015.12.014.
- Heupel, Mr, et al. “Shark Nursery Areas: Concepts, Definition, Characterization and Assumptions.” Marine Ecology Progress Series, vol. 337, May 2007, pp. 287–97. DOI.org (Crossref), https://doi.org/10.3354/meps337287.
- Kessel, S. T., et al. “A Review of Detection Range Testing in Aquatic Passive Acoustic Telemetry Studies.” Reviews in Fish Biology and Fisheries, vol. 24, no. 1, Mar. 2014, pp. 199–218. DOI.org (Crossref), https://doi.org/10.1007/s11160-013-9328-4.
- Ketchum, James T., et al. “Seasonal Changes in Movements and Habitat Preferences of the Scalloped Hammerhead Shark (Sphyrna Lewini) While Refuging near an Oceanic Island.” Marine Biology, vol. 161, no. 4, Apr. 2014, pp. 755–67. DOI.org (Crossref), https://doi.org/10.1007/s00227-013-2375-5.
- Legaard, Kasey R., and Andrew C. Thomas. “Spatial Patterns of Intraseasonal Variability of Chlorophyll and Sea Surface Temperature in the California Current.” Journal of Geophysical Research: Oceans, vol. 112, no. C9, 2007. Wiley Online Library, https://doi.org/10.1029/2007JC004097.
- Logan, Ryan K., et al. “Long-Term Tracking Captures the Timing of Ontogenetic Niche Shifts in Northeast Pacific White Sharks.” Ecosphere, vol. 15, no. 10, 2024, p. e70034. Wiley Online Library, https://doi.org/10.1002/ecs2.70034.
- Montalto, Kelsey H. “Juvenile White Sharks in Monterey Bay: Effects of Thermal Habitat Patchiness on Local Densities of a Novel Range Shifting Predator.” Thesis, 2025, p. 87.
- Oliver, Eric C. J., et al. “Longer and More Frequent Marine Heatwaves over the Past Century.” Nature Communications, vol. 9, no. 1, Apr. 2018, p. 1324. www.nature.com, https://doi.org/10.1038/s41467-018-03732-9.
- Pillans, Richard D., et al. “Long-Term Acoustic Monitoring Reveals Site Fidelity, Reproductive Migrations, and Sex Specific Differences in Habitat Use and Migratory Timing in a Large Coastal Shark (Negaprion Acutidens).” Frontiers in Marine Science, vol. 8, Feb. 2021, p. 616633. DOI.org (Crossref), https://doi.org/10.3389/fmars.2021.616633.
- Poloczanska, Elvira S., et al. “Responses of Marine Organisms to Climate Change across Oceans.” Frontiers in Marine Science, vol. 3, May 2016. DOI.org (Crossref), https://doi.org/10.3389/fmars.2016.00062.
- Ryan, J. P., et al. “Recurrent Frontal Slicks of a Coastal Ocean Upwelling Shadow.” Journal of Geophysical Research: Oceans, vol. 115, no. C12, Dec. 2010, p. 2010JC006398. DOI.org (Crossref), https://doi.org/10.1029/2010JC006398.
- Samara Chacon, Yamilla N., et al. “Differences in Juvenile White Sharks’ (Carcharodon Carcharias) Resource Use in Southern California Waters.” Wildlife Research, edited by Lauren Meyer, vol. 52, no. 8, Aug. 2025, p. WR24183. DOI.org (Crossref), https://doi.org/10.1071/WR24183.
- Spurgeon, Emily, et al. “The Influence of Micro-Scale Thermal Habitat on the Movements of Juvenile White Sharks in Their Southern California Aggregation Sites.” Frontiers in Marine Science, vol. 11, Apr. 2024. Frontiers, https://doi.org/10.3389/fmars.2024.1290769.
- Tanaka, Kisei R., et al. “North Pacific Warming Shifts the Juvenile Range of a Marine Apex Predator.” Scientific Reports, vol. 11, no. 1, Feb. 2021, p. 3373. www.nature.com, https://doi.org/10.1038/s41598-021-82424-9.
- Trautman, Nicholas, and Ryan K. Walter. “Seasonal Variability of Upwelling and Downwelling Surface Current Patterns in a Small Coastal Embayment.” Continental Shelf Research, vol. 226, Sept. 2021, p. 104490. ScienceDirect, https://doi.org/10.1016/j.csr.2021.104490.
- Woodson, C. B., et al. “Northern Monterey Bay Upwelling Shadow Front: Observations of a Coastally and Surface-Trapped Buoyant Plume.” Journal of Geophysical Research: Oceans, vol. 114, no. C12, 2009. Wiley Online Library, https://doi.org/10.1029/2009JC005623.