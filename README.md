# Power BI portfolio

- **[NYC Service Operations](service-operations/)** — Which boroughs report the most street-light and signal problems, where do requests take longest to close, and which open requests have aged past seven days?
- **[The Changing Grid](report/)** — Where did renewable growth coincide with falling fossil generation?

# The Changing Grid

## Did renewable growth displace fossil electricity?

Across the 192 economies with comparable data in 2019 and 2024, renewable generation rose by **2,855 TWh**. Fossil generation also rose, by **1,208 TWh**. The national and regional breakdowns show where that aggregate story holds and where it reverses.

![Wind and solar generation from 2010 through 2024](figures/wind-solar.svg)

## Six questions to explore

| Question | Where to look |
|---|---|
| Which economies fall furthest short of a renewable benchmark? | **Renewable targets** ranks the percentage-point shortfall. Change the year or move the target from 0% to 100%. |
| Which regions combine a high renewable share with substantial output? | **Regional mix** compares the share of electricity from renewables with the size of each region’s electricity system. |
| Where do wind and solar contribute the most electricity? | **Wind and solar** compares annual output and ranks regions for a selected year. |
| Did fossil output fall where renewables expanded? | **Fossil displacement** compares five-year changes for economies observed at both endpoints. Select a negative fossil change to investigate a decline. |
| Which regions generate electricity with fewer emissions per kWh? | **Carbon intensity** compares the selected year with the longer regional trend. |
| What happened inside a particular economy? | Right-click its row on **Renewable targets** or **Fossil displacement**, then choose **Drill through → Country profile** to see its generation and emissions history. |

## Explore the report

Download and extract the [portfolio ZIP](https://github.com/Owen-King1/Power-BI-Porfollio/archive/refs/heads/main.zip). Open **report/The Changing Grid.pbip** in Power BI Desktop and select **Home → Refresh**. The data snapshot is embedded and refreshes offline.

## How to read the comparisons

The snapshot covers 2010–2024 and uses the World Bank’s economy codes to exclude regional and world totals. Renewable share divides observed renewable output by generation in those same economies. Carbon intensity weights each available intensity observation by its generation. Coverage can vary between years. Five-year changes use only economies with both fossil and renewable observations at both endpoints. Missing observations stay blank.

The renewable benchmark is illustrative. At the default 50% threshold, 126 of 192 reporting economies fell below it in 2024. Weighted renewable share was 32.2%. Each page has its own comparison controls.

Generation and intensity come from the [Our World in Data Energy dataset and codebook](https://github.com/owid/energy-data). Geography follows the [World Bank economy metadata](https://api.worldbank.org/v2/country?format=json&per_page=400). Snapshot retrieved 6 December 2026.
