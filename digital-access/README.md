# Digital Access

Which economies are furthest from an internet-use target, and how has access changed?

## Open the report

Open [Digital Access.pbip](./Digital%20Access.pbip) in Power BI Desktop. If the visuals are empty on first open, select **Home → Refresh** to load the embedded public-data snapshot. Refresh uses the checked-in snapshot and works offline.

1. Choose a comparison year and adjust the **Internet use target (%)** parameter. The target line, gaps, and count of countries below target update together.
2. Select a region to narrow the comparison. Right-click a country row and choose **Drillthrough → Country profile** for the full annual series.
3. Open **Definitions and coverage** for calculation notes.

## Model and source data

The internet-use rate is weighted by population where both population and internet use are present. The subscriptions measures use their own complete-case coverage.
2010 to 2024. An internet user is someone who used the internet in the last three months. Subscription counts represent connections and can exceed 100 per 100 people.

The model uses one country-year fact, single-direction Country and Period dimensions, and disconnected comparison-year and target tables. Power Query reconstructs typed CSV snapshots locally. DAX uses the disconnected year for snapshot calculations and the target to compute gaps and count countries below it. The drillthrough page passes the country filter and keeps its full trend visible.

The snapshot was retrieved 2026-12-06 and contains 3,092 rows across 211 country or economy codes. Country and region labels use the World Bank country list. Aggregates are excluded.

- [Internet users](https://data.worldbank.org/indicator/IT.NET.USER.ZS)
- [Mobile subscriptions](https://data.worldbank.org/indicator/IT.CEL.SETS.P2)
- [Fixed broadband subscriptions](https://data.worldbank.org/indicator/IT.NET.BBND.P2)
- [Population](https://data.worldbank.org/indicator/SP.POP.TOTL)

## Reconciliation checks

With 2024 selected and all regions visible, the source snapshot gives a weighted rate of **72.67%**, **182** countries with observed values and **83** below the default 80% target. The United Kingdom rate is **95.47%**. Power BI display formats round rates to one decimal place.

Country-year CSV SHA-256: `ac1e3fd44ae2da5607d89d2406a2586788ecccd5c47785c53962c5efc10c3d6f`.
