🚗 Road Accident Analysis Dashboard – Power BI
📌 Project Overview

The Road Accident Analysis Dashboard is an interactive Power BI report designed to analyze road accident data and uncover insights related to accident severity, casualties, vehicle types, road conditions, weather conditions, and geographical locations.

The dashboard helps stakeholders, government agencies, and transportation departments monitor accident trends, identify high-risk areas, and make data-driven decisions to improve road safety.

📊 Dashboard Preview

🎯 Business Objective

The primary objectives of this dashboard are:

Analyze total accidents and casualties.
Monitor fatal, serious, and slight casualty trends.
Identify accident-prone locations.
Compare current year (CY) and previous year (PY) accident performance.
Understand the impact of road surface, weather, and light conditions on accidents.
Analyze casualties based on vehicle types.
📈 Key Performance Indicators (KPIs)

The dashboard tracks the following KPIs:

KPI	Value
Total CY Casualties	195.7K
Total CY Accidents	144.4K
CY Fatal Casualties	2.9K
CY Serious Casualties	27.0K
CY Slight Casualties	165.8K
🔍 Dashboard Features
1. Casualties by Vehicle Type

Displays casualties associated with different vehicle categories:

Agricultural Vehicles
Bikes
Buses
Cars
Other Vehicles
Vans
2. Monthly Trend Analysis

Compares:

Current Year Casualties
Previous Year Casualties

Helps identify seasonal accident patterns and trends.

3. Urban vs Rural Analysis

Provides percentage distribution of casualties across:

Urban Areas
Rural Areas
4. Road Type Analysis

Analyzes casualties across road categories:

Single Carriageway
Dual Carriageway
Roundabout
One Way Street
Slip Road
5. Light Condition Analysis

Shows accident distribution during:

Daylight
Dark Conditions
6. Geographical Analysis

Interactive map displaying accident hotspots across the United Kingdom.

7. Dynamic Filtering

Users can filter data based on:

Road Surface Type
Weather Conditions
🛠 Tools & Technologies Used
Tool	Purpose
Power BI Desktop	Dashboard Development
Power Query	Data Cleaning & Transformation
DAX	Calculations & KPIs
Data Modeling	Relationships & Schema Design
Bing Maps	Geographic Visualization
📂 Dataset Information

The dataset contains information related to:

Accident Date
Accident Severity
Vehicle Type
Road Type
Weather Conditions
Light Conditions
Urban/Rural Area
Location Coordinates
Casualty Count
📊 Key Insights
Accident Severity
Slight casualties account for the highest percentage of total casualties.
Fatal casualties represent a small percentage but require critical attention.
Vehicle Analysis
Cars contribute the highest number of casualties.
Bikes and Vans also show significant involvement in accidents.
Location Analysis
Major accident clusters are concentrated in densely populated urban regions.
Light Conditions
Most accidents occur during daylight hours.
A substantial number also occur under dark conditions.
Road Type Analysis
Single carriageways account for the majority of accidents and casualties.
📐 DAX Measures Used

Examples of measures created in Power BI:

Total Casualties =
SUM(AccidentData[Casualties])

Total Accidents =
DISTINCTCOUNT(AccidentData[Accident_Index])

CY Casualties =
CALCULATE(
    [Total Casualties],
    YEAR(AccidentData[Date]) = YEAR(TODAY())
)

PY Casualties =
CALCULATE(
    [Total Casualties],
    SAMEPERIODLASTYEAR(Calendar[Date])
)

Casualty YoY % =
DIVIDE(
    [CY Casualties] - [PY Casualties],
    [PY Casualties]
)
🚀 How to Use
Open the .pbix file in Power BI Desktop.
Refresh the dataset.
Use slicers to filter by:
Weather Condition
Road Surface Type
Explore interactive charts and maps.
Hover over visuals for detailed insights.
💡 Future Enhancements
Predictive accident analysis using Machine Learning.
Real-time accident monitoring.
Accident severity forecasting.
District-level drill-through reports.
Mobile-optimized dashboard.
👨‍💻 Author

Praful Dudhewar