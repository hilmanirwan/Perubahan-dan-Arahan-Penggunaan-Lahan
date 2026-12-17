# Land use change and spatial planning in Balikpapan

**East Kalimantan, Indonesia · 2014 and 2022**

For my 2022 final project at Politeknik Pertanian Negeri Samarinda, I used **QGIS and ArcGIS** to answer two questions. Where did land use change between 2014 and 2022? How closely did land use in 2022 match the city's spatial plan (RTRW)?

## Key findings

I identified **16 major land use transitions** between the two observations. A separate comparison with the spatial plan found **20,712.02 ha** where observed land use in 2022 differed from the planned designation. That figure measures deviations from the plan, regardless of whether the land changed use after 2014.

[![Land use in Balikpapan in 2014 and 2022](assets/penggunaan.jpg)](assets/penggunaan.jpg)

**Map key** · The five classes are non-agricultural land (*non pertanian*), agriculture (*pertanian*), bare land (*lahan terbuka*), built-up land (*lahan terbangun*) and water (*badan air*). In the transition legends, *ke* means “to.”

## Methods

[Read the step-by-step GIS and scalogram guide](Methods-Balikpapan.txt)

1. I applied dark object subtraction to Landsat imagery and used supervised classification to map the five land use classes.
2. I compared the two maps to identify transitions and calculate the area of each transition.
3. I overlaid the 2022 map on the 2012–2032 spatial plan to identify areas for review.
4. I used a scalogram to compare facilities and accessibility across districts. Balikpapan Kota and Balikpapan Utara tended to rank higher than the other districts.

## Maps

Open either map to inspect individual transitions and their locations.

| Land use transitions, 2014–2022 | Differences from the spatial plan, 2022 |
|---|---|
| [![Locations of land use transitions](assets/perubahan.jpg)](assets/perubahan.jpg) | [![Observed land use compared with planned designations](assets/rtrw.jpg)](assets/rtrw.jpg) |

**Sources** · Landsat imagery, city boundaries, Balikpapan's spatial plan and village potential statistics (Podes).
