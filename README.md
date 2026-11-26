# 30m Riparian Buffer (APP) Analysis — São João de Meriti (RJ)

Spatial analysis of 30-meter riparian **Permanent Preservation Areas (Áreas de Preservação Permanente — APP)** along municipal boundary watercourses and directly connected tributary segments in **São João de Meriti**, Rio de Janeiro State, Brazil, aligned with the **Brazilian Forest Code (Federal Law No. 12,651/2012)**.

![Boundary APP Buffer Map - São João de Meriti](maps/map_boundary_app_sjm.png)

## Key Results

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Analyzed Watercourse Length** | **24.51 km** (`24.5121 km`) | Across 45 hydrographic segments (boundary & connected tributaries) |
| **30m Riparian Buffer Area (APP)** | **131.85 ha** (`131.846 ha`) | Dissolved 30m buffer polygon |
| **Legal Reference** | **30 m** | Minimum riparian buffer width for watercourses up to 10 m wide (Law No. 12,651/2012) |
| **Coordinate Reference System** | **SIRGAS 2000 / UTM Zone 23S** | `EPSG:31983` (projected metric CRS) |

## Hydrographic & Methodological Notes

* **Boundary & Connected Tributaries:** In addition to watercourses running along the municipal border of São João de Meriti, tributary segments that intersect or connect directly to the boundary network were retained. Hydrologically, retaining connected tributaries avoids artificial cuts at confluences and better reflects continuity along drainage networks and legal riparian corridors.
* **Metric Calculations:** Vector layers were projected to `SIRGAS 2000 / UTM Zone 23S (EPSG:31983)` prior to metric calculations in QGIS:
  * `length_km`: calculated in kilometers from projected line length.
  * `area_ha`: calculated in hectares (`area_m2 / 10,000`) on the dissolved 30m buffer geometry.

## Geoprocessing Workflow (QGIS)

1. **Data Acquisition & Inspection:** Acquired municipal administrative boundaries (`IBGE`) and hydrographic network data (`INEA / MPRJ`, 1:25,000 scale).
2. **Spatial Filtering:** Selected boundary watercourses and directly connected tributary segments intersecting the municipal border (`sjm_rivers`).
3. **Reprojection:** Standardized working layers to `SIRGAS 2000 / UTM Zone 23S (EPSG:31983)`.
4. **Buffer Generation & Dissolve:** Generated a **30-meter** buffer around `sjm_rivers` (rounded cap/join style) and dissolved overlapping geometries into a continuous APP layer (`buffer_sjm`).
5. **Metric Fields & Summary:** Computed `length_km` and `area_ha` in real-number format and extracted totals via QGIS statistical summary tools.
6. **Cartographic Layout:** Produced a 300 DPI map in English with UTM grid coordinates, scale bar, north arrow, legend, CRS metadata, and data sources.

## Data Sources

* **Municipal Boundary:** IBGE (Brazilian Institute of Geography and Statistics).
* **Hydrography:** INEA / MPRJ (1:25,000 scale).
* **Basemap (Cartographic Context):** High-resolution satellite imagery loaded in QGIS for visual context only.

## Repository Structure

```text
├── README.md
├── maps/
│   └── map_boundary_app_sjm.png
├── project/
│   └── ... (QGIS project .qgz and processed vector layers)
└── data/
    └── ... (original/reference datasets or source notes)
