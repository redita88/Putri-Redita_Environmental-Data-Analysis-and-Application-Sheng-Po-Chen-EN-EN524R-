# Surface Ozone and Meteorological Factors in Pingzhen, Taiwan

## 1. Project Overview

This project investigates the relationships between surface ozone (O₃), air temperature, and relative humidity at Pingzhen Monitoring Station, Taiwan, in 2026.

The analysis focuses on hourly ozone concentrations, 8-hour rolling averages, daily maximum 8-hour average (MDA8), and seasonal differences in ozone–meteorology relationships.

## 2. Research Question

How do the relationships between air temperature, relative humidity, and surface ozone concentrations vary across selected months representing spring, summer, and fall at Pingzhen Monitoring Station in 2026?

## 3. Data Description

- Data source: Taiwan Ministry of Environment (MOENV)
- Monitoring station: Pingzhen
- Station ID: 20
- Study year: 2026
- Temporal resolution: Hourly

### Study Period

| Season | Month | Expected Observations | Valid Observations |
|---|---|---:|---:|
| Spring | April | 720 | 717 |
| Summer | August | 744 | 737 |
| Fall | October | 744 | 736 |
| Total | | 2,208 | 2,190 |

### Variables

| Variable | Description | Unit |
|---|---|---|
| O3 | Surface ozone concentration | ppb |
| AMB_TEMP | Ambient air temperature | °C |
| RH | Relative humidity | % |

## 4. Methodology

### 4.1 Data Acquisition and Preprocessing

- Retrieve hourly air quality data through the MOENV API.
- Convert raw data into a structured hourly dataset.
- Standardize timestamps and numerical values.
- Identify and remove duplicate records.
- Identify missing and invalid observations.

### 4.2 Data Quality Assessment

Data quality was assessed by examining missing values, duplicate records, hourly completeness, and the availability of boundary data required for rolling average calculations.

### 4.3 Eight-Hour Rolling Average and MDA8

Two completeness criteria were compared:

- 75% completeness: At least 6 valid hourly observations.
- 100% completeness: All 8 hourly observations must be valid.

The strict 100% completeness criterion was selected for the final analysis.

Daily MDA8 was calculated as the maximum valid 8-hour rolling average within each day, using a study-specific minimum requirement of 18 valid rolling windows per day.

### 4.4 Statistical Analysis

The relationships between ozone and meteorological variables were evaluated using:

- Pearson correlation coefficient (r)
- Spearman rank correlation coefficient
- Coefficient of determination (R²)
- Simple linear regression
- Scatter plot visualization

### 4.5 Seasonal Comparison

Hourly ozone–meteorology relationships were compared across April, August, and October to investigate differences among the selected months representing spring, summer, and fall.

## 5. Results and Major Findings

### 5.1 Seasonal Correlation Results

| Season | Temperature (r) | Temperature (R²) | RH (r) | RH (R²) |
|---|---:|---:|---:|---:|
| Spring | 0.114 | 0.013 | -0.418 | 0.175 |
| Summer | 0.634 | 0.401 | -0.513 | 0.264 |
| Fall | 0.217 | 0.047 | -0.496 | 0.246 |

### 5.2 Scientific Interpretation

Temperature showed a positive correlation with hourly ozone concentrations across all three selected months.

The strongest relationship was observed in August (r = 0.634), when temperature alone explained approximately 40.1% of hourly ozone variability through simple linear regression.

In contrast, temperature showed relatively weak relationships with ozone in April and October.

Relative humidity consistently exhibited a negative correlation with ozone concentrations across all three months. Higher relative humidity was generally associated with lower ozone concentrations.

These relationships may reflect differences in solar radiation, cloud cover, and atmospheric photochemical conditions. However, these mechanisms cannot be directly confirmed using the current dataset.

Overall, temperature exhibited a stronger linear association with ozone during summer, while relative humidity showed more consistent negative associations across the selected months.

## 6. Visualization

The project includes the following visualizations:

- Hourly ozone versus temperature and relative humidity.
- Eight-hour rolling average scatter plots.
- Daily MDA8 scatter plots.
- Combined temperature and relative humidity visualization.
- Seasonal comparison of hourly ozone and meteorological factors.

### Seasonal Comparison

![Seasonal Comparison](figures/Fig_Seasonal_Hourly_Ozone.png)

## 7. Research Limitations

- Only one selected month represents each season.
- Winter conditions were not included.
- Missing observations may affect rolling average and MDA8 calculations.
- Solar radiation, wind speed, NOx, and VOC concentrations were not included.
- Temperature and relative humidity may be correlated with each other.
- Temporal autocorrelation may affect statistical inference.
- Correlation does not establish causation.

## 8. Future Research

The next stage of this project will explore tree-based machine learning methods to investigate nonlinear relationships between meteorological variables and surface ozone concentrations.

Potential methods include:

- Decision Tree Regression
- Random Forest Regression
- Feature importance analysis
- Time-series cross-validation
- Model performance evaluation

Machine learning analysis is currently planned and has not been finalized.

## 9. Research Progress

### Revised Week 11

- [x] Data acquisition
- [x] Data preprocessing
- [x] Data quality assessment
- [x] Hourly ozone analysis
- [x] Eight-hour completeness comparison
- [x] Daily MDA8 calculation
- [x] Seasonal hourly comparison
- [x] Pearson correlation analysis
- [x] Scientific interpretation
- [x] Research limitations

### Next Stage

- [ ] Machine learning dataset preparation
- [ ] Tree-based model development
- [ ] Model validation and evaluation
- [ ] Feature importance analysis
- [ ] Final scientific interpretation

## 10. Software and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- SciPy
- Requests

## 11. Reproducibility

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Provide a valid MOENV API key if data retrieval is required.
5. Run the notebook cells sequentially to reproduce the analysis.

API keys and other sensitive credentials are not included in this repository.

## 12. Data Source

Taiwan Ministry of Environment (MOENV)

https://data.moenv.gov.tw/

## 13. Author

- Student ID: 11570018
- Department of Environmental Engineering
- Chung Yuan Christian University (CYCU)
- Course: Environmental Data Analysis
- Year: 2026
## W6 — Environmental Statistics

**Notebook:** `notebooks/05_statistics.ipynb`

### Research Question
How is relative humidity (RH) related to air temperature (AMB_TEMP) in the Taiwan environmental dataset?

### Selected Variables
- `RH`: Relative Humidity (%)
- `AMB_TEMP`: Air Temperature (°C)

### Statistical Analysis
1. Descriptive statistics: mean, median, SD, Q1, Q3, and IQR.
2. Distribution of relative humidity.
3. IID bootstrap 95% confidence interval for mean RH.
4. Lag-1 temporal autocorrelation assessment.
5. Pearson and Spearman correlation between `AMB_TEMP` and `RH`.
6. Sensitivity analysis using IQR-based potential RH outliers.

### Main Findings
- Mean RH: **64.84%**
- Median RH: **65.00%**
- SD: **9.15%**
- IQR: **12.00%**
- IID bootstrap 95% CI for mean RH: **64.01%–65.66%**
- Pearson correlation: **r = -0.500**
- Spearman correlation: **ρ = -0.402**
- Eight potential RH outliers were identified using the IQR rule.
- After temporarily excluding these potential outliers, Pearson correlation changed to **r = -0.445** and Spearman correlation to **ρ = -0.383**.

### Interpretation
Air temperature and relative humidity showed a moderate negative association in the analyzed dataset. The relationship remained negative after the potential outliers were temporarily excluded, although its magnitude became weaker.

### Limitations
The dataset contains only one calendar day of observations, which limits temporal representativeness. Temporal dependence may cause the IID bootstrap confidence interval to underestimate uncertainty, and a day-block bootstrap could not be applied because only one calendar day was available. The observed statistical association does not demonstrate causation.

### Reproducibility
Run `notebooks/05_statistics.ipynb` to reproduce the statistical summaries, figures, bootstrap analysis, correlations, and sensitivity analysis.
## Assignment 5 – Data QA/QC

This assignment evaluates the quality of the processed environmental
dataset from Assignment 4.

- Selected variables: AMB_TEMP and RH
- Starting observations: 476
- Missing AMB_TEMP/RH: 0
- Invalid RH outside 0–100%: 0
- Potential IQR outliers: 11
- Primary QA/QC dataset: 476 observations
- Sensitivity analysis: correlation changed from r = -0.500 to r = -0.409

Potential statistical outliers were flagged and retained rather than
automatically removed.
# Assignment 4 – Data Processing

## Research Question
How does relative humidity (RH) vary with air temperature (AMB_TEMP) in Taiwan?

## Data Source
- Provider: Taiwan Ministry of Environment (MOENV)
- Dataset: AQX_P_35
- Access method: MOENV Open Data API

## Processing Workflow
The Assignment 4 processing workflow is documented in `notebooks/03_processing.ipynb`.

The main processing steps are:
1. Retrieve AQX_P_35 data from the MOENV Open Data API.
2. Select AMB_TEMP and RH observations.
3. Convert concentration values to numeric format.
4. Remove invalid or missing concentration values.
5. Reshape the data from long to wide format by monitoring site and time.
6. Remove observations without complete AMB_TEMP–RH pairs.
7. Create the final analysis-ready table.

## Processed Output
`analysis_ready_temperature_humidity.csv`

The final analysis-ready dataset contains 476 complete temperature–humidity observations.



## W3 Data Source

### MOENV Air Quality Data

- Provider: Ministry of Environment (MOENV)
- Dataset: AQX_P_432 — Air Quality Index
- Access method: MOENV Open Data API
- Access date: 2026-10-01
- Temporal resolution: Hourly
- Raw snapshot: `data/raw/moenv_AQX_P_432_2026-10-01_sample.json`

**Known limitation:**  
The snapshot represents data available at the retrieval time and is not a complete historical dataset.

------------------------------------------------------------------------------------------------------------
# EN524R / CE801V — Week 2 GitHub Demo

## Research Question
How does PM2.5 vary over time at Zhongli station, and how is it related to basic meteorological conditions?

## Data
Teaching dataset: `data/sample/zhongli_aq_2025.csv`

Columns in the supplied sample:
- datetime
- station
- PM2.5
- O3
- NO2
- TEMP
- RH
- WS

## Workflow
1. Open `notebooks/01_air_quality_demo.ipynb`.
2. Run all cells from top to bottom.
3. Inspect the data and document one QA/QC decision.
4. Create an exploratory PM2.5 time-series figure.
5. Verify the notebook runs in both JupyterLab and Google Colab.

## Environment
Python 3 with:
- pandas
- matplotlib

Install dependencies with:

```bash
pip install -r requirements.txt
```

## Reproducibility Note
Large/raw datasets should not be committed to the repository. Use `data/sample/` for a small reproducible teaching sample and document the original data source in this README.

## AI Assistance
If AI tools are used, document what they assisted with and how the output was verified.
