🏭 Industrial Energy Insights — Power BI Dashboard

📌 Overview
The Industrial Energy Insights dashboard is an interactive Power BI report designed to monitor, analyze, and forecast energy consumption across industrial load types. It processes 417K+ kWh of energy records, providing real-time KPIs, trend analysis, and load distribution insights to support data-driven operational decision-making.

🎯 Objectives

Track total energy consumption, peak usage, and CO2 emissions over time
Compare energy usage across Load Types: Light, Medium, and Maximum
Monitor reactive power and power factor for electrical efficiency
Enable time-based drill-down by date range, weekday/weekend, and hour of day
Forecast future energy usage trends using historical patterns


📊 Dashboard Pages
Page 1 — Main Overview
VisualDescriptionKPI CardsTotal Energy, Avg Usage, CO2, Peak Usage, Power FactorReactive Power MonitoringAvg Lagging vs Leading Power Factor over timeAverage Usage by Day of WeekBar chart comparing daily consumption patternsUsage Trend by Load TypeLine chart for Light, Medium, Maximum load trendsLoad Type DistributionDonut chart — Maximum (44.46%), Medium (37.31%), Light (18.23%)Energy by Day of Week HeatmapColor-coded usage intensity by weekday
Page 2 — Forecast & Load Analysis
VisualDescriptionForecast ChartTime-series prediction of Average Usage (kWh)Avg Usage by Load TypeHorizontal bar — Maximum: 65, Medium: 41, Light: 11WeekStatus BreakdownWeekday (37.79) vs Weekend (12.30) usage comparison

📐 DAX Measures
Total Energy (kWh)        -- Sum of all energy consumption records
Average Usage (kWh)       -- Mean usage across filtered period
Total CO2 (tCO2)          -- Calculated emissions from energy usage
Peak Usage (kWh)          -- Maximum recorded usage value
Avg Lagging Power Factor  -- Average lagging power factor metric
Avg Leading Power Factor  -- Average leading power factor metric
Weekday Avg Usage         -- Average usage filtered to weekdays
Weekend Avg Usage         -- Average usage filtered to weekends
Load Type % Share         -- % contribution per load category
Usage Forecast            -- Predictive trend using time-series logic

🔍 Filters & Slicers
FilterOptionsDate Range16-01-2018 to 06-06-2018Load TypeLight Load, Medium Load, Maximum LoadWeek StatusWeekday, WeekendHour of DayAll / specific hours (0–23)

📈 Key Metrics
MetricValueTotal Energy417.31K kWhAverage Usage30.61 kWhTotal CO20 tCO2Peak Usage151.31 kWhAvg Lagging Power Factor82.85

🗂️ Dataset
AttributeDetailsSourceSteel Industry Energy DatasetRecords417,000+ kWh readingsDate RangeJanuary 2018 – June 2018Key ColumnsDateOnly, Load_Type, WeekStatus, Usage_kWh, CO2, Power FactorLoad CategoriesLight Load, Medium Load, Maximum Load

🛠️ Tools & Technologies
ToolPurposePower BI DesktopDashboard design and developmentDAXCustom measure calculationsPower QueryData cleaning and transformationSteel Industry DatasetSource data (CSV)

🚀 Getting Started

Open the .pbix file in Power BI Desktop
Go to Transform Data → Data Source Settings and point to your local Steel_industry_data.csv
Refresh the data and explore the dashboard


📁 Project Structure
industrial-energy-insights/
│
├── Industrial_Energy_Insights.pbix   # Main Power BI file
├── Steel_industry_data.csv           # Source dataset
└── README.md                         # Project documentation
