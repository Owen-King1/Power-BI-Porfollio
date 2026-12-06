# Electricity Transition

Where is power generation shifting towards renewables, and how large is the remaining gap?

## Open the report

Open [Electricity Transition.pbip](./Electricity%20Transition.pbip) in Power BI Desktop. If the visuals are empty on first open, select **Home → Refresh** to load the embedded public-data snapshot. Refresh uses the checked-in snapshot and works offline.

1. Choose a comparison year and adjust the **Renewable share target (%)** parameter. The target line, gaps, and count of countries below target update together.
2. Select a region to narrow the comparison. Right-click a country row and choose **Drillthrough → Country profile** for the full annual series.
3. Open **Definitions and coverage** for calculation notes.

## Model and source data

Renewable share weights each country by its electricity generation. Carbon intensity uses its own complete-case generation denominator.
Domestic electricity generation from 2010 to 2024. Renewable generation includes hydro, wind, solar and other renewables. Cross-border imports and exports are outside the generation mix.

The model uses one country-year fact, single-direction Country and Period dimensions, and disconnected comparison-year and target tables. Power Query reconstructs typed CSV snapshots locally. DAX uses the disconnected year for snapshot calculations and the target to compute gaps and count countries below it. The drillthrough page passes the country filter and keeps its full trend visible.

The snapshot was retrieved 2026-12-06 and contains 3,016 rows across 202 country or economy codes. Country and region labels use the World Bank country list. Aggregates are excluded.

- [OWID Energy dataset and codebook](https://github.com/owid/energy-data)
- [Ember yearly electricity methodology](https://ember-energy.org/data/yearly-electricity-data/)
- [World Bank economy metadata](https://api.worldbank.org/v2/country?format=json&per_page=400)

## Reconciliation checks

With 2024 selected and all regions visible, the source snapshot gives a weighted rate of **32.18%**, **192** countries with observed values and **126** below the default 50% target. The United Kingdom rate is **50.65%**. Power BI display formats round rates to one decimal place.

Country-year CSV SHA-256: `0c8c2f2b2225e034db076cfe497b1864473abf126d6ed3815050d1cd319ba0e9`.
