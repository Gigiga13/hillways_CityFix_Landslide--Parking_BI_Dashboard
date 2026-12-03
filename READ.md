# Hillways: Mountain Mobility Dashboards (Dharamshala)

> **Data note:** All data in this project is **synthetic**, created for the CityFix Buildathon. Numbers are illustrative and do not represent real incidents or parking usage.

Power BI dashboards for **Hillways**, our team's entry for the Tutedude Buildathon (CityFix). Hillways is a web platform for hillside road safety: citizens report accidents, travelers see affected roads, and a parking module shows the best times to park. This repo covers the **data analyst side**. [Link to the team's main repo/website]

## Dashboards

### 1. Landslide Overview
![Landslide overview](screenshots/landslide-overview.png)
- 5,479 unique landslide records mapped by location
- KPIs: steep-slope share (30° or steeper), average annual rainfall, average 1-day rain, near-urban share
- Filters: elevation band, slope band, land cover, unique records only
- Charts by elevation, slope, rainfall and land cover, plus a "densest zones" table on 0.25° grid cells

### 2. Parking Intelligence
![Parking dashboard](screenshots/parking-dashboard.png)
- KPIs: total capacity, average free spaces, peak free %, nearly-full %
- Filters: year, season, day of week
- Free % at peak by tourist spot, and capacity vs average free spaces by lot

## How I built it
1. Framed the questions: where do landslides cluster, and when is parking easy?
2. Prepared the synthetic data using [Python / Excel] and kept it labelled as synthetic.
3. Cleaned and modelled it in Power Query (parking uses two tables, `Parking` and `lots`: [describe how they relate]).
4. Grouped continuous values into elevation, slope and rainfall bands, and wrote DAX measures for the KPIs.
5. Designed the layout, theme and slicers, then tested every filter combination.

## Tech stack
Power BI Desktop, DAX, Power Query, [Python]

## Data dictionary
- Landslide: `unique_record`, `latitude`, `longitude`, `grid_cell`, `elevation_band`, `slope_band`, `rainfall_band`, `land_cover_assumed`, `rainfall_rx1day_mm` - [add a one-line meaning for each]
- Parking: `tourist_spot`, `total_spaces`, `day_of_week`, `season`, `Year` - [add meanings, and define "nearly full"]

## Limitations
Synthetic data; [land cover values are assumed]; static snapshot, no live feed.

## How to open
Install Power BI Desktop (free, Windows) and open a `.pbix` from `dashboards/`.

## Author
Girija Gade · [LinkedIn](https://www.linkedin.com/in/girija-gade/) · [GitHub](https://github.com/Gigiga13)
