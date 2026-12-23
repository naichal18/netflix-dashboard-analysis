# Netflix Content & User Behaviour Analytics Dashboard

An interactive Power BI dashboard built on a Netflix titles dataset, made as part of a
Data Analytics internship project (Python + SQL + Power BI).

![Dashboard preview](dashboard-preview.png)

## What it shows

- **Dataset:** 6,131 movies and 2,676 TV shows across **87 countries** and **75 release years** (1925–2021)
- **KPI cards:** total titles, movies vs TV shows, countries, release-year span
- **Content type split:** movies vs TV shows
- **Rating distribution:** TV-MA, TV-14, R, PG and the rest
- **Top countries** by content volume
- **Release-year trend** showing catalogue growth over time
- **Top genres** by number of titles

## Process

1. Loaded the raw titles dataset into pandas and profiled every column.
2. Cleaned it: handled missing values, removed duplicate records, fixed blank values in key
   columns, converted data types, and standardised the country, rating and genre fields.
3. Exported a clean dataset for the report layer.
4. Built the dashboard in Power BI: KPI cards plus charts for content type, top countries,
   ratings, release-year trend and genres.

## Findings

- Movies outnumber TV shows in the catalogue.
- The United States leads on content volume.
- TV-MA is the most common rating.
- Catalogue growth accelerated sharply after 2000.

## Files

| File | What it is |
| --- | --- |
| `Netflix Dashboard.pbix` | The Power BI report. Open with Power BI Desktop (free on Windows). |
| `dashboard-preview.png` | A screenshot of the dashboard, for anyone who does not have Power BI Desktop. |

## Tools

Python · pandas · NumPy · SQL · Power BI
