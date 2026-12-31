# EV Charging Network Operations Dashboard (Excel)

> **Note:** This project uses a synthetic (practice) dataset. The numbers are not real company data and are used only to demonstrate Excel dashboard skills.

An Excel dashboard project that analyses an EV charging network: revenue, energy demand, station performance, customer experience and maintenance. Everything is built in Excel only, with no coding and no other software.

## Skills Demonstrated

- PivotTables and PivotCharts
- Slicers and Timelines
- Data Model (Power Pivot) with table relationships
- DAX measures (Total Revenue, Completion Rate, Revenue per kWh and more)
- Excel Tables and helper columns
- Dashboard layout, KPI cards and colour design

## Dataset

| Table | Rows | Description |
|---|---|---|
| Charging_Sessions | 8,500 | One row per charging session (energy, duration, revenue, status, rating) |
| Station_Master | 36 | One row per station (city, zone, type, charger count) |
| Maintenance_Logs | 480 | One row per maintenance job (issue, severity, downtime, cost) |

- **Period:** January to November 2026
- **Data type:** Synthetic practice data
- **Relationships:** `Charging_Sessions[Station_ID]` and `Maintenance_Logs[Station_ID]` both link to `Station_Master[Station_ID]`

## Dashboards

### 1. Executive Overview

**Objective:** A one-page health check of the network: revenue, energy sold, sessions, completion rate and customer rating.

![Dashboard 1: Executive Overview](https://github.com/PallaviSoni685/EV-Charging-Excel-Dashboard/blob/main/screenshots/dashboard_1_executive_overview.png.png)

**KPIs:** Total Revenue, Energy Delivered, Total Sessions, Completion Rate, Average Rating, Open Maintenance Tickets

### 2. Revenue & Demand Trends

**Objective:** Show how revenue, energy and sessions change by month and weekday, and whether growth comes from volume or price.

![Dashboard 2: Revenue & Demand Trends](https://github.com/PallaviSoni685/EV-Charging-Excel-Dashboard/blob/main/screenshots/dashboard_2_revenue_demand.png.png)

**KPIs:** Total Revenue, Average Revenue per Session, Revenue per kWh, Average Charging Duration

### 3. Peak Hours & Time-of-Day

**Objective:** Find the busiest hours and days so the company can set peak tariffs, plan staff and keep chargers free at the right times.

![Dashboard 3: Peak Hours & Time-of-Day](https://github.com/PallaviSoni685/EV-Charging-Excel-Dashboard/blob/main/screenshots/dashboard_3_Peak_Hours_%26_Time-of-Day.png.png)

**KPIs:** Total Sessions, Total Revenue, Avg Duration Min

### 4. Station & City Performance

**Objective:** Rank cities and stations by revenue, energy and sessions per charger so managers can reward top sites, fix weak ones and decide where to add chargers.

![Dashboard 4: Station & City Performance](https://github.com/PallaviSoni685/EV-Charging-Excel-Dashboard/blob/main/screenshots/dashboard_4_Station_%26_City_Performance.png)

**KPIs:** Total Revenue, Total Chargers, Revenue per Charger, Sessions per Charger

## Key Insights

- The network earned about **₹48.3 lakh** from **8,500 sessions**, delivering about **2.52 lakh kWh**, with a **91.1%** session completion rate.
- **South** is the top-earning zone (about ₹16.5 lakh). **East** is the lowest (about ₹4.2 lakh) and has only 3 stations.
- **DC Fast and DC Ultra-fast chargers bring about 92% of revenue.**
- **May** was the strongest month and **February** the weakest (February also has fewer days).
- Average revenue per session is about **₹568**, and the average price earned is about **₹19.15 per kWh**.
- Weekday and weekend demand are very similar, so demand is steady across the week.

*These insights come from practice data and are for learning purposes only.*

## Coming Soon

| No. | Dashboard |
|---|---|
| 5 | Charger Type & Vehicle Mix |
| 6 | Session Quality: Failures & Interruptions |
| 7 | Customer Experience & Loyalty |
| 8 | Reliability & Maintenance |
| 9 | Station Health: Revenue vs Maintenance |

## Repository Structure

```
├── README.md
├── EV_Charging_Dashboard.xlsx        # Final workbook with dashboards
├── data/
│   └── EV_Charging_Operations_Dashboard_Project.xlsx   # Original dataset
└── screenshots/
    ├── dashboard_1_executive_overview.png
    └── dashboard_2_revenue_demand.png
    └── dashboard_3_Peak_Hours_&_Time-of-Day.png
    └── dashboard_4_Station_&_City_Performance.png
```

## How to Use

1. Download `EV_Charging_Dashboard.xlsx`.
2. Open it in **Excel 2016 or later** (Microsoft 365 recommended). The Data Model and slicers need desktop Excel.
3. Go to the `Dash_1` and `Dash_2` sheets and click the slicers to explore.
4. Use **Data → Refresh All** if you change the source data.

> GitHub's file preview does not show slicers or charts, so please download the file or view the screenshots above.

## Author

**Pallavi Soni**
[LinkedIn](www.linkedin.com/in/pallavisoni685) · [GitHub](https://github.com/PallaviSoni685)
