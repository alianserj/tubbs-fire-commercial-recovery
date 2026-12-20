# Data

Raw data is not included in this repository. Place the files in this folder as shown, then run the notebooks in order.

| Dataset | Source | Local path |
|---|---|---|
| Advan weekly patterns | Advan. Licensed and not redistributable; you need your own access | See notebook 01 |
| California Fire Perimeters (all) | CAL FIRE, https://gis.data.ca.gov/datasets/CALFIRE-Forestry::california-fire-perimeters-all | `data/calfire/` |
| 2019 TIGER/Line block groups, California | US Census Bureau, https://www2.census.gov/geo/tiger/TIGER2019/BG/tl_2019_06_bg.zip | `data/census/tl_2019_06_bg/` |
| ACS 2019 5-year: B01003 (total population), B19013 (median household income), B25003 (tenure) | https://data.census.gov | `data/census/` |

Expected layout:

```
data/
├─ calfire/
│  └─ California_Fire_Perimeters_(all).shp   (+ .dbf, .prj, .shx, .cpg)
└─ census/
   ├─ ACSDT5Y2019.B01003-Data.csv
   ├─ ACSDT5Y2019.B19013-Data.csv
   ├─ ACSDT5Y2019.B25003-Data.csv
   └─ tl_2019_06_bg/
      └─ tl_2019_06_bg.shp   (+ .dbf, .prj, .shx, .cpg)
```
