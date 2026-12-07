# Where does NYC street-service demand turn into a backlog?

Open the [Power BI report](https://github.com/Owen-King1/Power-BI-Porfollio/raw/refs/heads/main/service-operations/Service%20Operations.pbix) in Power BI Desktop to explore the saved snapshot of street-light and traffic-signal requests.

| Question | Page |
|---|---|
| How many requests arrived, how many closed, and how many are still open? | **Overview** compares weekly intake, closures and workload by borough. |
| When and where does demand concentrate? | **Demand** breaks intake down by date, weekday, borough and problem type. |
| Where are residents waiting longest for closure? | **Resolution** compares the median with the 90th percentile and tracks the share closed within seven days. |
| Which open requests need attention first? | **Backlog** ranks the oldest cases and shows how many have been open more than seven days in each borough. |
| Does intake differ between rainy and dry days? | **Weather** compares requests per observed day and places daily volume alongside temperature and precipitation. |
| Which records explain a change in a chart? | **Request explorer** filters individual requests by intake week, borough, problem and status. |

For a case review, start on **Backlog**, select a borough and inspect its oldest open requests. Use **Resolution** for the same borough to compare the age of outstanding work with closure times for completed requests. The seven-day benchmark is illustrative. Open status reflects the extraction snapshot. The weather comparison describes an association.

## Data and access

The report uses [NYC Open Data 311 requests](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2020-to-Present/erm2-nwe9) and [Open-Meteo historical weather](https://open-meteo.com/en/docs/historical-weather-api). The editable project reads the [processed CSV exports](https://github.com/Owen-King1/service-operations-intelligence/tree/main/data/processed) on refresh. To inspect the model and report definitions, download the repository and open **Service Operations.pbip** with its adjacent report and semantic model folders.
