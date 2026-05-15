# Melbourne Property Investment Intelligence Dashboard

## Project Overview

This project is an interactive Shiny dashboard developed using R for analysing Melbourne housing market trends. The dashboard enables users to explore property prices, suburb-level insights, geographic distributions, and machine learning predictions through interactive visualisations.

The project combines exploratory data analysis, data visualisation, and predictive analytics to support property investment decision-making.

---

## Features

- Interactive Shiny Dashboard
- Region and price range filtering
- Property price distribution analysis
- Distance from CBD vs property price analysis
- Top 10 most expensive suburbs
- Property type comparison
- Geographic property price map using Leaflet
- Machine Learning model insights using Random Forest
- Interactive Plotly visualisations

---

## Technologies Used

- R
- Shiny
- ggplot2
- Plotly
- dplyr
- leaflet
- randomForest
- tidyverse

---

## Dataset

Dataset used:
- Melbourne Housing Market Dataset

Main variables analysed:
- Property Price
- Region
- Distance from CBD
- Property Type
- Suburb
- Building Area
- Number of Rooms

---

## Dashboard Tabs

### Overview
Provides high-level market statistics and property price distributions.

### Market Analysis
Explores relationships between property prices and distance from Melbourne CBD.

### Suburb Insights
Displays the top-performing suburbs based on median property prices.

### Property Type Analysis
Compares property prices across houses, townhouses, and units.

### Map View
Visualises geographic property price distribution across Melbourne using an interactive map.

### ML Model Insights
Displays Random Forest prediction results and model performance metrics.

---

## Dashboard Screenshots

### Overview
![Overview](screenshots/overview.png)

### Market Analysis
![Market Analysis](screenshots/market_analysis.png)

### Suburb Insights
![Suburb Insights](screenshots/suburb_insights.png)

### Property Type Analysis
![Property Type Analysis](screenshots/property_type_analysis.png)

### Map View
![Map View](screenshots/map_view.png)

### ML Model Insights
![ML Model Insights](screenshots/ml_model_insights.png)

---

## Key Insights

- Properties closer to Melbourne CBD generally have higher prices.
- Houses tend to be more expensive than units and townhouses.
- Premium suburbs consistently show significantly higher median prices.
- Property prices show clear geographic clustering patterns across Melbourne.
- Random Forest models capture property price trends reasonably well.

---

## How to Run the Project

1. Open the project in RStudio.

2. Install required packages:

```r
install.packages(c(
  "shiny",
  "tidyverse",
  "plotly",
  "leaflet",
  "randomForest",
  "scales",
  "shinythemes",
  "caret"
))
```

3. Run the Shiny app:

```r
runApp("app")
```

---

## Project Structure

```text
melb_property_dashboard/
│
├── app/
│   └── app.R
│
├── data/
│   └── raw/
│       └── Melbourne_housing_FULL.csv
│
├── screenshots/
│   ├── overview.png
│   ├── market_analysis.png
│   ├── suburb_insights.png
│   ├── property_type.png
│   ├── map_view.png
│   └── ml_model.png
│
├── 01_data_cleaning_eda.qmd
├── README.md
└── melb_property_dashboard.Rproj
```

---

## Author

Siddhi Jadhav

Master of Business Analytics
Monash University
