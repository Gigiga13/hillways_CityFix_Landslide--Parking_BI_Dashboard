# Hillways: Mountain Mobility Dashboards (Dharamshala)

> **Data note:** All data in this project is **synthetic**, created for the CityFix Buildathon. Numbers are illustrative and do not represent real incidents or parking usage.

Power BI dashboards for **Hillways**, our team's entry for the Tutedude Buildathon (CityFix). Hillways is a web platform for hillside road safety: citizens report accidents, travelers see affected roads, and a parking module shows the best times to park. This repo covers the **data analyst side**. 
Landing page: [https://hillways-frontend-1x4yet5eb-abhimanyu-kaushiks-projects.vercel.app/]
Project Repository which includes analysis part : https://github.com/AbhimanyuKaushik/HillWays

## Dashboards

### 1. Landslide Overview
![Landslide overview](Screenshots/Landslide.png)
- 5,479 unique landslide records mapped by location
- KPIs: steep-slope share (30° or steeper), average annual rainfall, average 1-day rain, near-urban share
- Filters: elevation band, slope band, land cover, unique records only
- Charts by elevation, slope, rainfall and land cover, plus a "densest zones" table on 0.25° grid cells

### 2. Parking Intelligence
![Parking dashboard](Screenshots/Parking.png)
- KPIs: total capacity, average free spaces, peak free %, nearly-full %
- Filters: year, season, day of week
- Free % at peak by tourist spot, and capacity vs average free spaces by lot

## How I built it
1. Framed the questions: where do landslides cluster, and when is parking easy?
2. Prepared the synthetic data using ChatGPT and Claude based on Dharamshala news updates and kept it labelled as synthetic.
3. Cleaned and modelled it in Power Query (parking uses two tables, `Parking` and `lots`: [describe how they relate]).
4. Grouped continuous values into elevation, slope and rainfall bands, and wrote DAX measures for the KPIs.
5. Designed the layout, theme and slicers, then tested every filter combination.

## Tech stack
Power BI Desktop, DAX, Power Query, Python

## 📊 Data Attributes

### 1. Landslide Dataset

| Attribute | Description |
|---|---|
| `unique_record` | Unique identifier assigned to each landslide record. |
| `latitude` | Geographical latitude of the incident location. |
| `longitude` | Geographical longitude of the incident location. |
| `grid_cell` | Identifies the geographical grid cell associated with the location. |
| `elevation_band` | Represents the altitude category of the geographical area. |
| `slope_band` | Indicates the steepness category of the terrain. |
| `rainfall_band` | Represents the rainfall intensity or range category. |
| `land_cover_assumed` | Assumed land-cover type, such as forest, vegetation, or built-up areas. |
| `rainfall_rx1day_mm` | Maximum rainfall recorded over a single day, measured in millimetres. |

### 2. Parking Dataset

| Attribute | Description |
|---|---|
| `tourist_spot` | Name of the tourist location associated with the parking facility. |
| `total_spaces` | Total number of parking spaces available at the location. |
| `day_of_week` | Day associated with the parking record, such as Monday or Sunday. |
| `season` | Season associated with the parking record, such as summer, winter, or monsoon. |
| `Year` | Calendar year associated with the parking record. |

### Parking Occupancy Classification

| Occupancy (%) | Status | Description |
|---|---|---|
| 0–49% | Low | More parking spaces are available. |
| 50–79% | Moderate | Reasonable parking availability. |
| 80–89% | High | Limited parking spaces are available. |
| 90–99% | Nearly Full | Very few parking spaces remain. |
| 100% | Full | All parking spaces are occupied. |

**Nearly Full Definition:** A parking location is considered nearly full when its occupancy reaches 90% or more but remains below 100%.

**Occupancy Formula:**

Occupancy (%) = (Occupied Spaces / Total Spaces) × 100

### Dataset Notes

- The landslide dataset uses synthetic records based on simulated incidents in Dharamshala.
- The parking dataset is based on sample data.
- Occupancy calculations require occupied-space and total-capacity values.
- The current prototype demonstrates analytical insights and does not represent live incident or parking data.

---

## 📁 Repository Structure

```text
hillways_CityFix_Landslide--Parking_BI_Dashboard/
│
├── Dashboard/
│   └── Hillways Parking Dashboard.pbix
│   └──Landslide overview.pbix
│
├── Screenshots/
│   ├── Landslide.png
│   ├── Parking.png
│
├── Screenshots/
│   ├── dharamshala_parking_merged_2025_2026(ML).csv
│   ├── landslide_modelling_dataset_12409(ML).csv
│   ├── landslide_prepared.csv
│   ├── lots.csv
│   ├──parking_merged_clean.csv
│
└── README.md
```

## Limitations
Synthetic data; [land cover values are assumed]; static snapshot, no live feed.

## Author
Girija Gade · [LinkedIn](https://www.linkedin.com/in/girija-gade/) · [GitHub](https://github.com/Gigiga13)
