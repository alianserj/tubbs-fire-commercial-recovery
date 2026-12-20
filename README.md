# Post-Wildfire Commercial Recovery in Santa Rosa, CA (2017–2019)

Did commercial foot traffic in Greater Santa Rosa recover after the October 2017 Tubbs Fire, and were the losses concentrated in particular places or neighbourhoods? This project answers that with mobility, Census and fire-perimeter data, then compares three recovery-grant strategies for the City of Santa Rosa Economic Development Division.

Course project for SYDE 730 (Geospatial Data Analysis), University of Waterloo, Fall 2026.

![Final grant priority map](outputs/figures/05_final_grant_priority_map.png)

## Key findings

- The typical storefront had **13.2% fewer weekly visits in 2019 than in 2017** (median recovery ratio 0.868 across 2,535 matched stores).
- Losses clustered in space (Moran's I, pseudo-p = 0.001), including outside the burn scar. **8 of the 10 worst corridors lay outside the fire perimeter**, so a burn-perimeter map alone would miss most commercial distress.
- Sector mattered: hotels had a median 36.1% decline (Kruskal–Wallis across six sectors, H = 28.06).
- Income showed no citywide relationship with recovery (Spearman ρ = 0.006), but local models showed opposite income patterns near and far from the fire.
- **Survivorship stress test:** imputing 80–95% losses for the 30 closed stores moved burn-zone losses from −48.3% to between −50.9% and −54.4%, while unburned areas shifted only 1.1–2.2 points.
- **Recommendation:** a two-tier grant strategy covering 11 corridors and 492 stores: 5 burn-edge rebuild corridors and 6 unburned, low-income corridors. Looser eligibility rules kept all 11 and added only 3–4 corridors.

## Data

| Dataset | Use |
|---|---|
| Advan weekly patterns (274,369 weekly records, 4,047 points of interest, 78 weeks) | Weekly commercial visits |
| 2019 TIGER/Line block groups, California | Neighbourhood boundaries (168 block groups) |
| ACS 2015–2019 5-year estimates | Population, median household income, renter share |
| CAL FIRE fire perimeters | Tubbs Fire burn scar (148.41 km²) |

Advan data is licensed and **not included**. Public data sources and folder layout are in [`data/README.md`](data/README.md).

Study windows are January–September 2017 and January–September 2019. These windows avoid the Q4 2017 evacuations, 2018 debris removal and 2020 COVID-19 effects. All spatial work uses NAD83 / UTM Zone 10N (EPSG:26910). At Santa Rosa's latitude, distances computed in WGS84 would shrink east–west by 21.35%.

## Pipeline

| Notebook | What it does |
|---|---|
| `01_Ingestion_and_CRS.ipynb` | Out-of-core DuckDB ingestion of the 78 weekly files, NAICS filtering to consumer sectors, ZIP and block-group code normalisation, CRS checks and distortion calculation |
| `02_Cleaning_and_Spatial_Join.ipynb` | Survivor and closure cohorts, placeholder-date handling, recovery ratio, Census spatial join and vintage cross-check |
| `03_NonSpatial_EDA_and_Feedback.ipynb` | Outlier review, de-stacking of 279 duplicate strip-mall pins, sector and income tests (Kruskal–Wallis, Spearman) |
| `04_Spatial_Modeling_and_Hotspots.ipynb` | Moran's I with 999-permutation inference, OLS with standard errors clustered by block group, detrended variogram (682 m residual range), geographically weighted regression, 700 m kernel density hotspots, corridor ranking |
| `05_StressTest_and_Policy_Recommendations.ipynb` | Closure stress test, grant alternatives, two-tier corridor selection and sensitivity checks |

## Selected figures

| Spatial clustering | Survivorship stress test |
|---|---|
| ![Local recovery clusters](outputs/figures/04a_visual_clusters_preview.png) | ![Stress test](outputs/figures/05a_survivorship_stress_test.png) |

## How to run

1. Install Python and the packages in `requirements.txt`:
   ```bash
   pip install -r requirements.txt
   ```
2. Download the public data into `data/` as described in [`data/README.md`](data/README.md). The Advan data requires your own licensed access.
3. Run the notebooks in order, 01 to 05. Each notebook writes its outputs to `outputs/` for the next one.

## Limitations

- Advan measures foot traffic, not revenue or profit.
- A survivor-based model cannot observe 2019 outcomes for closed businesses. The stress test bounds this.
- Closure dates can be recorded after the fact and are not exact fire-caused events.
- ACS income is suppressed in four commercial block groups (71 stores). These stores are kept for spatial analysis and excluded only from income models.
- GWR's roughly 1.9 km window captures broad gradients and may smooth over narrow street-level corridors.
- Grant rankings support decisions. They do not prove that a given intervention will cause recovery.

## Author

Ali Anser Jaffri, MASc candidate, Systems Design Engineering, University of Waterloo
