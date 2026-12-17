<h1 align="center">🗺️ Land Use Change &amp; Spatial Planning</h1>
<p align="center"><strong>Balikpapan · East Kalimantan, Indonesia · 2014 &amp; 2022</strong><br>GIS Analyst</p>

<p align="center">
  <img alt="QGIS" src="https://img.shields.io/badge/QGIS-589632?style=for-the-badge&amp;logo=qgis&amp;logoColor=white">
  <img alt="ArcGIS" src="https://img.shields.io/badge/ArcGIS-2C7AC3?style=for-the-badge&amp;logo=arcgis&amp;logoColor=white">
  <img alt="Landsat" src="https://img.shields.io/badge/Landsat-38576B?style=for-the-badge">
</p>

<p align="center">
  <a href="Methods-Balikpapan.txt"><b>📖 Methods guide</b></a>
</p>

For my final project at Politeknik Pertanian Negeri Samarinda, I mapped how land use changed over eight years and compared the 2022 map with the city's spatial plan (RTRW).

| 🔄 Change between 2014 and 2022 | 📍 2022 land use compared with the spatial plan |
|:---:|:---:|
| **16 major transitions** | **20,712.02 ha** |
| Patterns of change between land use classes | Area where observed use differed from the 2012–2032 plan |

## 🗺️ Land use in 2014 and 2022

[![Land use in Balikpapan in 2014 and 2022](assets/penggunaan.jpg)](assets/penggunaan.jpg)

**Map key** · The five classes are non-agricultural land (*non pertanian*), agriculture (*pertanian*), bare land (*lahan terbuka*), built-up land (*lahan terbangun*) and water (*badan air*). In the transition legends, *ke* means “to.”

### Comparing change with planned use

The left map tracks changes over time. The right map shows where land use differed from the plan, even if it had stayed the same since 2014.

| Land use transitions, 2014–2022 | Differences from the spatial plan, 2022 |
|---|---|
| [![Locations of land use transitions](assets/perubahan.jpg)](assets/perubahan.jpg) | [![Observed land use compared with planned designations](assets/rtrw.jpg)](assets/rtrw.jpg) |

## 🧭 Methods

1. I applied dark object subtraction to Landsat imagery and used supervised classification to map the five land use classes.
2. I compared the two maps to identify transitions and calculate the area of each transition.
3. I overlaid the 2022 map on the 2012–2032 spatial plan to identify areas for review.
4. I used a scalogram to compare facilities and accessibility across districts. Balikpapan Kota and Balikpapan Utara tended to rank higher than the other districts.

[Follow the classification, overlay and scalogram workflow →](Methods-Balikpapan.txt)

**Sources** · Landsat imagery, city boundaries, Balikpapan's spatial plan and village potential statistics (Podes).

---

<p align="center">
  <a href="https://github.com/hilmanirwan"><b>🌍 GIS portfolio</b></a> &nbsp; · &nbsp; <a href="https://github.com/hilmanirwan/Identifikasi-Lahan-Sawah">Samarinda</a> &nbsp; · &nbsp; <a href="https://github.com/hilmanirwan/Analisis-Suhu-Permukaan">Panimbang</a>
</p>
