# Spatiotemporal Urban Growth Analysis & CA–ML Projection: Bilaspur City (1995–2035)

<!-- Replace YOUR_ZENODO_ID after creating v1.0.0 release on Zenodo -->
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.YOUR_ZENODO_ID.svg)](https://doi.org/10.5281/zenodo.YOUR_ZENODO_ID)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0000--4846--1023-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0000-4846-1023)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

An open-science, cloud-reproducible geospatial study analyzing **30 years of Land Use / Land Cover (LULC) change (1995–2025)** across Bilaspur City, Chhattisgarh, and simulating **Business-As-Usual (BAU) urban expansion through 2030 and 2035** using a hybrid **Cellular Automata–Machine Learning (CA–ML)** framework in Google Earth Engine and Python.

![Bilaspur Urban Growth Infographic Poster (1995–2035)](6_bilaspur_urban_growth_poster_1995_2035.png)

---

## Study Area & Objectives

* **Location:** Bilaspur City, Chhattisgarh, India (`22.0797° N, 82.1409° E`)
* **Spatial Extent:** 12 km buffer radius (`448.27 km²`) covering the City Core, Sarkanda, Koni, Uslapur, Sakri, Tifra, Sirgitti, Bilaspur Jn, Mopka, and surrounding peri-urban corridors.
* **Research Gap Addressed:** Previous LULC studies on Bilaspur largely conclude around 2017–2020 without reproducible code. This project extends monitoring through **2025**, quantifies multi-directional sprawl via **Shannon's Normalized Entropy ($H_n$)**, and delivers a validated **2030–2035 spatial urban projection**.

---

## Methodology & Validation

1. **Dual-Season Phenological Stacking (GEE):** Built cloud-masked dry-season (Feb–May) and post-monsoon (Oct–Jan) composites from Landsat 5 TM (`1995, 2005, 2010`) and Landsat 8/9 OLI (`2015, 2021, 2025`) with spectral indices (`NDVI`, `NDBI`, `MNDWI`, `BSI`, and seasonal `NDVI_diff`) to distinguish dry paddy fields from built-up surfaces.
2. **Sensor-Native Random Forest Classification:** Trained dedicated 150-tree Random Forest classifiers on purified `ESA WorldCover 2021` + `JRC GHSL` reference masks, refined with a 3×3 spatial majority filter and backward urban persistence consistency rule.
   * **Landsat 5 Validation (1995 & 2005):** Overall Accuracy = **93.02%** | Kappa ($\kappa$) = **0.907**
   * **Landsat 8/9 Validation (2015 & 2025):** Overall Accuracy = **87.83%** | Kappa ($\kappa$) = **0.838**
3. **Spatial CA–ML Modeling & Hindcast Validation (Python):** Combined 12 spatial drivers (distance to urban edge, multi-scale 3×3 / 7×7 / 15×15 CA neighborhoods, growth momentum, distance to core, distance to Arpa River, directional cosines, barren plots, and NASA SRTM elevation/slope) with Markov Chain transition demand and strict water-body constraints.
   * **2025 Hindcast Validation (2005–2015 model tested against actual 2025):** Overall Accuracy = **88.88%** | Kappa ($\kappa$) = **0.619** | ML ROC-AUC = **0.796**

---

## Key Quantitative Results

### 40-Year Urban Trajectory & Sprawl Entropy (1995–2035)

| Year | Type | Built-up (km²) | Built-up (%) | Vegetation & Agri (km²) | Radial Entropy ($H_n$) | Directional Entropy ($H_n$) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **1995** | Observed | 10.23 | 2.28% | 417.53 | 0.695 | 0.862 |
| **2005** | Observed | 27.29 | 6.09% | 395.71 | 0.833 | 0.940 |
| **2015** | Observed | 40.18 | 8.96% | 382.42 | 0.869 | 0.959 |
| **2025** | Observed | 79.60 | 17.76% | 350.34 | 0.968 | 0.982 |
| **2030** | Projected (BAU) | 97.73 | 21.80% | — | — | — |
| **2035** | Projected (BAU) | 114.94 | 25.64% | — | — | — |

### Shifting Growth Corridors

* **Historical Leaders (1995–2025):** South (`+11.73 km²`, Tifra–Sirgitti–NH-130), South-East (`+10.30 km²`), and East (`+9.78 km²`, Sarkanda–Mopka).
* **Projected Pressure Hotspots (2025–2035):** North-West (`+8.11 km²`), West (`+7.31 km²`), and East (`+5.13 km²`) along Koni, Uslapur, Sakri, and eastern corridors.
* **Top Spatial Drivers:** Distance to existing built-up edge (`0.166`), 3×3 CA neighborhood density (`0.117`), and distance to urban core (`0.093`).

---

## Visual Outputs

| File | Description |
| :--- | :--- |
| `0_bilaspur_study_area_locator.png` | 3-tier India → Chhattisgarh → Bilaspur locator & 2025 Landsat 8/9 RGB |
| `1_bilaspur_lulc_1995_2025.png` | Four-panel decadal LULC classification maps (1995–2025) |
| `2_lulc_area_change_chart.png` | Built-up vs. vegetation trade-off and radial Shannon's Entropy trend |
| `3_directional_growth_matrix.png` | 8-direction compass radar chart and fastest-growing corridor ranking |
| `4_builtup_expansion_1995_2025.png` | Georeferenced 30-year concentric urban sprawl footprint with landmarks |
| `5_bilaspur_projection_2030_2035.png` | Urbanization probability surface, 2030–2035 CA–ML map, and 40-year curve |
| `6_bilaspur_urban_growth_poster_1995_2035.png` | Complete publication-ready geospatial infographic summary poster |

---

## Companion Research

* **Urban Climate & Thermal Assessment:** [Spatial Assessment of Urban Heat Island and Land Surface Temperature Dynamics in Bilaspur City, Chhattisgarh](https://github.com/YuvrajDahariya/bilaspur-urban-heat-island) (`DOI: 10.5281/zenodo.25821008`)

---

## Tools & Data Sources

* **Platform & Libraries:** Google Earth Engine, Google Colab, Python (`numpy`, `pandas`, `matplotlib`, `scipy`, `scikit-learn`)
* **Datasets:** USGS Landsat 5/8/9 Collection 2 Level-2, ESA WorldCover v200 (10 m), JRC GHSL P2023A, NASA SRTM 30 m DEM

---

## Author

**Yuvraj Dahariya** (M.A. Geography, UGC-NET)  
ORCID: [0009-0000-4846-1023](https://orcid.org/0009-0000-4846-1023) | LinkedIn: [yuvraj-dahariya-7a5059331](https://www.linkedin.com/in/yuvraj-dahariya-7a5059331)
