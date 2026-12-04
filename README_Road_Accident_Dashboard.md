# Road Accident Analysis Dashboard

## Project Overview

The **Road Accident Analysis Dashboard** is a Power BI project that explores historical road accident data from the United Kingdom. It presents accident patterns and helps users examine how accidents and casualties vary across time, road conditions, locations, vehicle types and accident severity.

The project is designed for descriptive analysis and interactive exploration. It does not predict future accidents or establish the causes of accidents.

## Dashboard Pages

The report contains four pages:

1. **Road Accident Analysis** – Provides an overall view of road accident information and key patterns.
2. **Road & Conditions** – Explores road and environmental factors such as road type, weather, road surface and junction-related information.
3. **Severity & Vehicles** – Examines accident severity, vehicle categories and related accident information.
4. **Time Analysis** – Explores accident trends across months, days of the week, years and lighting conditions.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query – data preparation and transformation
- DAX (Data Analysis Expressions) – calculated tables, columns and measures
- Microsoft Excel – source dataset

## Dataset

The project uses a UK road accident dataset provided in Excel format.

The dataset includes fields such as accident date, day of the week, accident severity, number of casualties and vehicles, road type, road surface, weather, light conditions, junction details, urban/rural area, local authority district, latitude, longitude and vehicle type.

**Dataset note:** The source dataset is not included by default in this repository. Before sharing it, confirm that its licence or source terms allow redistribution. Otherwise, obtain it from the original source and update the data-source path in Power BI.

## Data Preparation

The Power Query steps in the saved project include:

1. Promoting the first row as column headers.
2. Setting appropriate data types for the columns.
3. Correcting `Fetal` to `Fatal` in `Accident_Severity`.
4. Replacing null values in `Road_Type` with `Other`.

These are the transformations present in the saved query. Missing values in other columns have not all been replaced.

## Data Model and DAX

A calendar table is created using the minimum and maximum values of `Data[Accident Date]`. It includes year, month name and month number fields for time-based analysis.

The model includes measures for:

- Current-year accident count (YTD)
- Previous-year accident count
- Year-over-year accident change
- Current-year casualties (YTD)
- Previous-year casualties
- Year-over-year casualty change

The calendar table supports date-based analysis and time-intelligence calculations.

## Map Visual

The **Casualties by Location** map uses:

- **Location:** `Local_Authority_(District)`
- **Latitude:** `Latitude` (Average)
- **Longitude:** `Longitude` (Average)
- **Tooltips:** Sum of `Number_of_Casualties` and sum of `Number_of_Vehicles`

Casualty and vehicle totals are displayed in the map tooltips when a user hovers over a location.

## Repository Contents

Suggested repository structure:

```text
Road-Accident-Analysis-Dashboard/
├── README.md
├── .gitignore
├── project_dax.Report.zip
├── project_dax.SemanticModel.zip
└── Screenshots/
    ├── page-1-road-accident-analysis.png
    ├── page-2-road-and-conditions.png
    ├── page-3-severity-and-vehicles.png
    └── page-4-time-analysis.png
```

Add the `Screenshots` folder after saving screenshots of your actual report pages. The filenames above are suggestions.

## How to View the Project

1. Install Microsoft Power BI Desktop.
2. Clone or download this repository.
3. Extract the report and semantic model archives if needed.
4. Open the Power BI report/project using the files provided.
5. If the source Excel dataset is not included, obtain it from its original source and update the data-source path in Power BI.
6. Refresh the data if required.

> Note: The repository contains the report and semantic model archives. The exact way to open the project depends on the Power BI file format you export or save from Power BI Desktop.

## Future Enhancements

- Integrate regularly updated or real-time accident data.
- Apply machine learning to investigate accident-risk patterns.
- Improve the map to highlight accident-prone locations more clearly.
- Add analysis of driver behaviour and traffic volume, if suitable data is available.
- Compare road accident patterns across countries, including India, using appropriate datasets.

## Limitations

- The dataset represents road accidents in the UK; its patterns should not automatically be generalised to other countries.
- The dashboard analyses historical data.
- The visualisations show patterns and associations, not proof of cause and effect.
- The quality of the analysis depends on the completeness and accuracy of the source data.



---

Please retain the original dataset attribution and comply with the dataset's licence or terms of use if you share or reuse it.
