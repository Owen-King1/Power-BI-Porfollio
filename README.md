# Power BI portfolio

Two source-controlled Power BI Desktop projects built with public data. Each report includes an overview, a country profile accessible through drillthrough, a definitions page, and a target parameter.

| Project | Business question | Public source |
|---|---|---|
| [Electricity Transition](electricity-transition/) | Where is electricity generation shifting towards renewables? | Our World in Data Energy |
| [Digital Access](digital-access/) | Which economies are furthest from an internet-use target? | World Bank World Development Indicators |

Open either `.pbip` file in Power BI Desktop and refresh to load its embedded data snapshot. The project READMEs list the source links, report interactions and reconciliation values.

Both projects use PBIR for report definition and TMDL for the semantic model. Data stays inside the reproducible project source, and report filters and parameters work offline after import.

## 2024 findings

- Renewables accounted for **32.2%** of weighted electricity generation across the covered economies. **126 of 192** reporting economies were below the report's initial **50%** benchmark.
- Estimated internet use was **72.7%** of the population covered by the available observations. **83 of 182** reporting economies were below the initial **80%** benchmark.

The two benchmarks are adjustable report parameters. Each project documents its observation coverage, weighting and exclusions.
