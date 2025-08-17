# Sales Forecasting Time Series Analysis

This project performs time series analysis on furniture store sales data to forecast future sales using ARIMA and SARIMA models.

## Project Overview

This notebook analyzes sales data from a furniture store to understand patterns, trends, and seasonal variations in sales. The goal is to build forecasting models that can predict future sales based on historical data.

## Dataset

The analysis uses the Store Sales Forecasting Dataset from Kaggle:
- **Source**: https://www.kaggle.com/datasets/tanayatipre/store-sales-forecasting-dataset
- **Size**: 2,121 records with 21 columns
- **Period**: 2014-2017
- **Focus**: Furniture sales data

## Features

- **Data Exploration**: Comprehensive analysis of sales patterns
- **Data Visualization**: Multiple visualization techniques including:
  - Time series plots
  - Sales distribution histograms
  - Seasonal decomposition
  - Autocorrelation and partial autocorrelation plots
- **Statistical Testing**: Augmented Dickey-Fuller (ADF) test for stationarity
- **Forecasting Models**:
  - ARIMA (AutoRegressive Integrated Moving Average)
  - SARIMA (Seasonal ARIMA)
- **Model Comparison**: Performance evaluation of different forecasting approaches

## Installation

1. Clone this repository or download the notebook
2. Install required dependencies:

```bash
pip install -r requirements.txt
```

## Usage

1. Ensure you have the dataset file `stores_sales_forecasting.csv`
2. Open the Jupyter notebook:

```bash
jupyter notebook time_series_analysis.ipynb
```

3. Run all cells to perform the complete analysis

## Key Findings

- The sales data shows clear seasonal patterns with recurring peaks and troughs
- There's an overall upward trend in sales over the analysis period
- The SARIMA model outperforms the basic ARIMA model due to its ability to capture seasonal patterns
- The ADF test confirms the data is stationary (p-value: 0.000085)

## Models

### ARIMA Model
- **Order**: (5,1,0)
- Captures basic autoregressive patterns and trends

### SARIMA Model
- **Order**: (1,1,1)x(1,1,1,12)
- Incorporates seasonal components with 12-month periodicity
- **Better Performance**: More accurately captures seasonal sales patterns

## Results

The SARIMA model provides superior forecasting accuracy compared to the ARIMA model, as it successfully captures both the overall trend and seasonal variations in the furniture sales data.

## File Structure

```
sales_forecasting/
├── time_series_analysis.ipynb    # Main analysis notebook
├── requirements.txt              # Python dependencies
└── README.md                    # Project documentation
```

## Dependencies

- pandas: Data manipulation and analysis
- numpy: Numerical computing
- matplotlib: Basic plotting
- seaborn: Statistical data visualization
- plotly: Interactive plotting
- statsmodels: Statistical modeling and time series analysis
- scikit-learn: Machine learning utilities
- jupyter: Notebook environment

## Future Improvements

- Incorporate external factors (holidays, promotions, economic indicators)
- Experiment with advanced forecasting methods (Prophet, LSTM)
- Add cross-validation for more robust model evaluation
- Implement automated model parameter tuning

## License

This project is for educational and analysis purposes.