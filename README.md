# Airline Delay Analysis

**Data Analytics Capstone Project — Understanding Flight Delays, Cancellation Patterns and Their Root Causes**

A historical analysis of airline and airport operations from August 2013 to August 2023. This project uses Python to identify operational disruption patterns, quantify the major contributors to arrival delays, compare performance using weighted metrics, and develop evidence-based business recommendations.

[Project report (PDF)](reports/Airline_Delay_Analysis_Report.pdf) · [Data analysis notebook](notebooks/01_Data_Understanding.ipynb) · [Visualization notebook](notebooks/02_Data_Visualization.ipynb)

## Project at a glance

| Metric | Result |
|---|---:|
| Original records | 171,666 |
| Cleaned records | 171,426 |
| Data retention | 99.86% |
| Original / cleaned columns | 21 / 26 |
| Airlines / airports analyzed | 21 / 391 |
| Monthly reporting periods | 121 |
| Total reported flights | 62,146,805 |
| Flights delayed by at least 15 minutes | 11,375,095 |
| Cancelled flights | 1,290,923 |
| Diverted flights | 148,007 |
| Total arrival delay minutes | 726,758,355 |
| Weighted delay percentage | 18.30% |
| Weighted cancellation percentage | 2.08% |
| Weighted diversion percentage | 0.24% |
| Combined disruption percentage | 20.62% |

Project scope: **10 official tasks, 42 business questions, 14 required visualizations and 4 supplementary visualizations.**

## Objectives

- Inspect, clean and prepare historical flight-operation data.
- Compare airline and airport performance using counts, delay durations and weighted rates.
- Investigate monthly, yearly and seasonal patterns, including the unusual 2020–2021 period.
- Quantify the contribution of each of the five delay categories.
- Apply descriptive statistics, IQR outlier detection and correlation analysis.
- Translate analytical findings into measurable operational recommendations.

## Dataset

The supplied dataset is `Airline_Delay_Cause.csv`. Each observation represents aggregated monthly statistics for an airline and an airport, rather than an individual flight. The original dataset contains 21 airline codes and 395 airport codes; 391 airport codes remain after cleaning.

| Field(s) | Description |
|---|---|
| `year`, `month` | Reporting year and calendar month |
| `carrier`, `carrier_name` | Airline identifier and name |
| `airport`, `airport_name` | Airport identifier and name |
| `arr_flights` | Reported flight count used as the denominator |
| `arr_del15` | Arrivals delayed by at least 15 minutes |
| `arr_cancelled`, `arr_diverted` | Cancelled and diverted flight counts |
| `arr_delay` | Total arrival delay minutes |
| `carrier_ct`, `weather_ct`, `nas_ct`, `security_ct`, `late_aircraft_ct` | Attributed delayed-flight counts; fractional values are retained |
| `carrier_delay`, `weather_delay`, `nas_delay`, `security_delay`, `late_aircraft_delay` | Delay minutes attributed to each cause |

The five delay categories are carrier, weather, National Airspace System (NAS), security and late aircraft. The dataset was supplied with the capstone assignment. No external data is required to reproduce the analysis. Original publication details and redistribution permissions are not established here; verify them before publishing the raw dataset publicly.

## Technologies used

| Tool | Purpose |
|---|---|
| Python 3 | Data processing and analysis |
| NumPy | Numerical calculations and validation |
| Pandas | Cleaning, feature engineering, aggregation and statistics |
| Matplotlib | Charts and image exports |
| Seaborn | Statistical visualizations |
| Google Colab / Jupyter | Notebook-based execution and documentation |

## Methodology

### 1. Data understanding and cleaning

- Inspected dimensions, data types, descriptive statistics, identifiers, reporting coverage and missing values.
- Removed 240 records with no usable operational measurements.
- Filled 203 missing `arr_del15` values with zero after confirming all reported flights in those records were cancelled or diverted and attributed delay measures were zero.
- Preserved valid zero values, fractional attributed counts and legitimate extreme observations. No duplicate records or duplicate airline-airport-month keys were found.
- Grouped by airline and airport codes to avoid splitting historical name variations.
- Preserved three records with attribution discrepancies; 723 delay minutes remain unattributed and are documented separately.

### 2. Feature engineering

Five additional columns were created:

| Feature | Definition |
|---|---|
| `date` | First day of the reporting month, constructed from year and month |
| `month_name` | Calendar month name |
| `delay_percentage` | `arr_del15 / arr_flights * 100` |
| `cancellation_percentage` | `arr_cancelled / arr_flights * 100` |
| `diversion_percentage` | `arr_diverted / arr_flights * 100` |

For group comparisons, aggregate flight counts before dividing. For example:

```text
Weighted delay rate (%) = sum(delayed flights) / sum(reported flights) × 100
Combined disruption (%) = sum(delayed + cancelled + diverted) / sum(reported flights) × 100
```

Zero denominators are treated as undefined, not as zero performance rates. The combined disruption rate is a project-specific operational metric.

### 3. Exploratory and statistical analysis

Analysis covers airline and airport rankings, annual and calendar-month trends, chronological monthly trends, seasonality, attributed delay categories, descriptive statistics, variance, standard deviation, quartiles, percentiles and Pearson correlation. IQR flags use the 1.5 × IQR rule; flagged records are retained rather than automatically removed. Supplementary analyses evaluate airline consistency, Spearman correlation and hypothetical delay reductions.

Annual comparisons distinguish the partial years 2013 and 2023. Calendar-month averages account for the extra August reporting period.

## Key findings

### Best-performing airlines

Ranked by lowest combined disruption percentage, with at least 100,000 reported flights and 12 distinct reporting months.

| Rank | Airline | Code | Combined disruption |
|---:|---|---|---:|
| 1 | Hawaiian Airlines | HA | 13.11% |
| 2 | Delta Air Lines | DL | 15.02% |
| 3 | Endeavor Air | 9E | 16.03% |

All three are below the overall 20.62% benchmark. Delta also has the lowest annual weighted delay-rate standard deviation (2.14 percentage points) among the eight carriers with complete monthly coverage from 2014 to 2022. Consistency and lowest disruption rate are distinct criteria.

### Airports requiring operational improvement

Ranked by total arrival delay minutes, to prioritize investigation of cumulative delay burden.

| Rank | Airport | Code | Delay minutes | Delay rate |
|---:|---|---|---:|---:|
| 1 | Chicago O'Hare International | ORD | 40,507,725 | 19.32% |
| 2 | Dallas/Fort Worth International | DFW | 36,402,812 | 18.59% |
| 3 | Hartsfield-Jackson Atlanta International | ATL | 34,955,219 | 14.29% |

Together these airports contribute 15.39% of total arrival delay minutes. By weighted delay rate among airports with at least 100,000 reported flights, Newark (EWR), San Juan (SJU) and San Francisco (SFO) are additional priorities.

### Major delay causes

| Cause | Total delay minutes | Share of recorded delay minutes |
|---|---:|---:|
| Late aircraft | 283,144,335 | 38.96% |
| Carrier | 246,370,897 | 33.90% |
| NAS | 157,823,639 | 21.72% |
| Weather | 38,153,170 | 5.25% |
| Security | 1,265,591 | 0.17% |
| Unattributed | 723 | 0.000099% |

The three largest categories account for 94.58% of all arrival delay minutes. The denominator includes the unattributed residual; rounded percentages may obscure it.

![Delay cause contribution](visualizations/05_Delay_Cause_Contribution.png)

### Time-based and statistical insights

- Summer has the highest weighted seasonal delay rate (21.48%), versus 14.82% in autumn.
- 2019 has the highest annual delay duration (95,889,721 minutes). Among complete years, 2020 has the lowest delay duration but the highest cancellation count (281,034).
- From 2019 to 2020, reported flight volume fell 36.83%, while cancellation counts increased 108.29%. The changes coincide with the pandemic period; the dataset alone does not establish their cause.
- July has the greatest weather-related delay duration (4,817,474 minutes). June–August account for 35.74% of all recorded weather delay minutes.
- Record-level arriving and delayed flight counts have a Pearson correlation of +0.9180. Airport-level flight volume and weighted delay rate have a very weak linear association (+0.0406).
- Arrival delay minutes have a right-skewed distribution (mean 4,239.49; median 1,018). IQR identifies at least one potentially extreme value in 48.09% of cleaned records; these records are retained.

![Annual arrival delay trends](visualizations/03_Yearly_Arrival_Delay_Trends.png)

## Visualizations

The second notebook contains the following chart outputs, exported at 300 DPI. Links are relative to the project root.

| No. | Visualization | Image |
|---:|---|---|
| 1 | Top 10 airlines by total delay minutes | [PNG](visualizations/01_Top10_Airlines_Delay_Minutes.png) |
| 2 | Top 10 airports by delayed flights | [PNG](visualizations/02_Top10_Airports_Delayed_Flights.png) |
| 3 | Year-wise arrival delay trends | [PNG](visualizations/03_Yearly_Arrival_Delay_Trends.png) |
| 4 | Monthly delay trends | [PNG](visualizations/04_Monthly_Delay_Trends.png) |
| 5 | Delay cause contribution | [PNG](visualizations/05_Delay_Cause_Contribution.png) |
| 6 | Arrival delay distribution | [PNG](visualizations/06_Arrival_Delay_Distribution.png) |
| 7 | Delay percentage box plot | [PNG](visualizations/07_Delay_Percentage_Boxplot.png) |
| 8 | Monthly record count | [PNG](visualizations/08_Monthly_Record_Count.png) |
| 9 | Correlation heatmap | [PNG](visualizations/09_Correlation_Heatmap.png) |
| 10 | Airline stacked delay causes | [PNG](visualizations/10_Airline_Stacked_Delay_Causes.png) |
| 11 | Arriving versus delayed flights | [PNG](visualizations/11_Arriving_vs_Delayed_Flights.png) |
| 12 | Five delay category subplots | [PNG](visualizations/12_Five_Delay_Categories_Subplots.png) |
| 13 | Airline cancellation percentage | [PNG](visualizations/13_Airline_Cancellation_Percentage.png) |
| 14 | Airport diversion statistics | [PNG](visualizations/14_Airport_Diversion_Statistics.png) |
| 15 | Delay count versus percentage (supplementary) | [PNG](visualizations/15_Delay_Count_vs_Percentage.png) |
| 16 | Airport volume versus delay rate (supplementary) | [PNG](visualizations/16_Airport_Volume_vs_Delay_Rate.png) |
| 17 | Airline performance consistency (supplementary) | [PNG](visualizations/17_Airline_Performance_Consistency.png) |
| 18 | Relative late-aircraft delay burden (supplementary) | [PNG](visualizations/18_Late_Aircraft_Delay_Burden.png) |

## Business recommendations

| Priority | Proposed action | Performance indicator |
|---:|---|---|
| 1 | Improve aircraft rotation planning and turnaround coordination | Late-aircraft minutes per flight |
| 2 | Strengthen crew, maintenance and ground-service coordination without compromising safety | Carrier minutes per flight |
| 3 | Coordinate scheduling and airport capacity with air traffic authorities | NAS minutes per flight |
| 4 | Develop airport-specific improvement plans for high-impact airports | Airport delay rate and total minutes |
| 5 | Strengthen weather monitoring and seasonal contingency planning | Weather minutes per flight |
| 6 | Review schedule feasibility, reserve resources and aircraft availability | Weighted cancellation rate |
| 7 | Implement a performance monitoring dashboard | Monthly weighted disruption KPIs |
| 8 | Investigate transferable practices of reliable and consistent airlines | Combined disruption rate and annual variability |

**Illustrative improvement scenario:** reducing late-aircraft and carrier delay minutes by 10% each and NAS delay minutes by 5% would yield an arithmetic reduction of 60.84 million delay minutes, or 8.37% of the historical total, assuming all other delay minutes remain unchanged. This is a hypothetical calculation, not a forecast or a guaranteed saving.

## Project structure

```text
Airline_Delay_Analysis/
├── dataset/
│   ├── Airline_Delay_Cause.csv
│   └── Airline_Delay_Cleaned.csv
├── notebooks/
│   ├── 01_Data_Understanding.ipynb
│   └── 02_Data_Visualization.ipynb
├── outputs/                         # Exported analytical CSV summaries
├── visualizations/                  # 14 required + 4 supplementary PNGs
├── reports/
│   └── Airline_Delay_Analysis_Report.pdf
└── README.md
```

The `outputs/` directory contains airline and airport comparisons, time-based analyses, delay-cause summaries, descriptive statistics, correlation results, advanced question summaries and final business insights. The cleaned CSV is a generated intermediate file. If the raw data cannot be redistributed, obtain the supplied CSV separately and place it in `dataset/`.

## How to run the project

### Google Colab (recommended)

1. Open [Google Colab](https://colab.research.google.com/) and upload `notebooks/01_Data_Understanding.ipynb` using **File → Upload notebook**.
2. Execute the cells from the beginning. When prompted by `files.upload()`, select `dataset/Airline_Delay_Cause.csv`.
3. Complete Tasks 1–9. Verify the cleaned dataset has 171,426 rows and 26 columns and download the generated cleaned CSV as `Airline_Delay_Cleaned.csv`. If the export uses another filename, rename the file or update the second notebook's loading path accordingly.
4. Upload `notebooks/02_Data_Visualization.ipynb` in Colab. Run its setup cells and upload the cleaned CSV when prompted. The notebook reconstructs its own analytical summaries and does not require the first notebook's runtime variables.
5. Execute Task 10, advanced questions 33–42 and final business insight cells. Inspect chart labels, observations and validation outputs.
6. Download the exported CSV and visualization ZIP files, extract them into `outputs/` and `visualizations/`, and save the executed notebooks in `notebooks/`.
7. Review the [final PDF report](reports/Airline_Delay_Analysis_Report.pdf) against the generated results.

Colab runtime storage is temporary. Keep local or Drive copies of the cleaned data, executed notebooks and generated files before disconnecting.

### Local Jupyter (optional)

Install the required libraries in a Python 3 environment:

```bash
python -m pip install numpy pandas matplotlib seaborn scipy pillow jupyter
jupyter notebook
```

Open the two notebooks in the same order as above. Replace Colab-specific `files.upload()` and `files.download()` calls with local paths and normal file saves; adjust CSV input and chart output paths to match the project directory. Exact package versions were not pinned in this workflow.

## Limitations

- Records represent monthly aggregates rather than individual flights; individual delay mechanisms and exact departure times cannot be identified.
- Historical coverage ends in August 2023 and is not a current assessment of airline performance.
- Airline and airport reporting coverage changes over time. The first and last years are incomplete, and August has an extra reporting period.
- Rankings depend on selected eligibility thresholds, metrics, geographical conditions and operating networks.
- Statistical associations do not establish causal effects. Strong count correlations can reflect shared flight volume; some delay measures are mathematically related.
- The 723 unattributed minutes remain documented; IQR flags are not necessarily errors.
- Intervention costs, feasibility and actual savings are not measured by this dataset.

## Conclusion

The project demonstrates an end-to-end data analytics workflow, transforming historical operational records into interpretable metrics, statistical findings and business recommendations. The concentration of delay minutes in late-aircraft, carrier and NAS categories provides a practical starting point for operational investigation, while weighted performance indicators help prevent misleading comparisons based only on flight volume.

The complete answers to all 42 business questions, methodology, visualizations and detailed interpretations are available in the two notebooks and the [project report](reports/Airline_Delay_Analysis_Report.pdf).
