# COVID-19 Data Analysis Project

## Overview
This project analyzes global COVID-19 data using Python with pandas, numpy, matplotlib, and seaborn. It provides visualizations and statistical insights for confirmed cases, deaths, and recoveries across multiple countries.

## Features
- **Data Loading**: Fetches COVID-19 data from online sources
- **Data Preparation**: Calculates daily cases, deaths, rolling averages, death rates, and recovery rates
- **Visualizations**:
  - Line plots for total confirmed cases
  - 7-day average daily cases and deaths
  - Bar plots for latest case comparisons
  - Correlation heatmap

## Countries Analyzed
The project analyzes COVID-19 data for 25 countries:
- India, US, Brazil, Russia, United Kingdom
- France, Germany, Spain, Italy, China
- Japan, Mexico, South Africa, Argentina, Canada
- Australia, Netherlands, Turkey, Poland, Indonesia
- Saudi Arabia, Pakistan, Bangladesh, Egypt, Nigeria

## Requirements
```
pandas
numpy
matplotlib
seaborn
```

Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn
```

## Usage
Run the script:
```bash
python Syntecxhub_covid_19
```

## Output
- **Console**: Dataset info, peak cases report, latest statistics
- **Charts**: Line plots, bar plots, heatmap (displayed via plt.show())
- **CSV**: `covid_final_report.csv` - Latest statistics export

## Project Structure
```
Syntecxhub_covid_19    # Main Python script
covid_final_report.csv # Generated output file
README.md             # This file
```

## Key Metrics
- **Daily Cases**: New confirmed cases per day
- **7-Day Average**: Smoothed trend line for better visualization
- **Death Rate (%)**: (Deaths / Confirmed) × 100
- **Recovery Rate (%)**: (Recovered / Confirmed) × 100

## Insights Generated
1. US had highest cumulative confirmed cases
2. India experienced a major second wave surge
3. Brazil showed prolonged infection growth
4. Rolling averages reveal real trends clearly
5. Recovery rates improved over time
6. Death rates gradually declined later
7. Strong positive correlation exists among variables
8. Final report exported as covid_final_report.csv