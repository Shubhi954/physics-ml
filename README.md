# Strata | Physics-Guided Weather Forecasting

An ongoing Scientific Machine Learning (SciML) project investigating temperature-tendency learning and physically motivated priors for short-term atmospheric temperature forecasting.

## Overview

Strata explores the integration of data-driven neural networks with physical intuition for atmospheric modeling, beginning with one-hour-ahead temperature forecasting for Delhi, India.

## Dataset

Historical meteorological data obtained through the Open-Meteo Historical Weather API.

- Location: Delhi, India
- Period: January–December 2024
- Temporal resolution: Hourly
- Total observations: 8,784
- Forecast horizon: 1 hour

Meteorological variables include temperature, relative humidity, surface pressure, cloud cover, wind speed and shortwave solar radiation.

## Methodology

- Meteorological data preprocessing and exploratory analysis
- Chronological 80:20 train-test split
- Cyclical temporal encoding
- Temperature lag features (1, 2, 3, 6 and 24 hours)
- Rolling 24-hour temperature mean
- Persistence baseline
- Neural network-based forecasting
- Temperature-tendency learning
- Physically motivated feature exploration

### Temperature-Tendency Learning

Rather than directly predicting the next-hour temperature, the neural network learns the temperature change:

$$\Delta T_t = T_{t+1} - T_t$$

The final forecast is reconstructed as:

$$\hat{T}_{t+1} = T_t + \widehat{\Delta T_t}$$

### Neural Network Architecture

    14 Input Features
          |
    Dense (64) + ReLU
          |
    Dense (32) + ReLU
          |
    Dense (1)
          |
    Predicted Temperature Change
          |
    Next-Hour Temperature

Training configuration:

- Framework: PyTorch
- Optimizer: Adam
- Learning rate: 0.001
- Loss function: Mean Squared Error
- Training epochs: 500

## Preliminary Results

| Model | MAE (°C) | RMSE (°C) |
|---|---:|---:|
| Persistence Baseline | 0.9828 | 1.2478 |
| Original Neural Network | 1.3375 | 1.6477 |
| Lag-Feature Neural Network | 1.3168 | 1.6882 |
| Temperature-Tendency Neural Network | **0.6324** | **0.8283** |

The temperature-tendency model achieved:

- **35.7% lower MAE** than the persistence baseline.
- **33.6% lower RMSE** than the persistence baseline.

These preliminary experiments motivate further investigation into tendency-based atmospheric forecasting.

## Physics-Guided Exploration

The current research stage investigates physically motivated proxies for atmospheric heating and cooling.

| Feature | Formulation | Correlation with ΔT |
|---|---|---:|
| Solar Radiation | R | +0.256 |
| Thermal Difference | T − T_24h_mean | −0.154 |
| Wind Exchange | W × Thermal Difference | −0.153 |

A candidate empirical temperature-tendency formulation for future investigation is:

$$\Delta T \approx \alpha R - \beta D - \gamma WD$$

where:

- R represents solar radiation.
- D represents temperature deviation from its trailing 24-hour mean.
- W represents wind speed.
- α, β and γ are coefficients to be estimated.

This formulation represents a simplified physical hypothesis rather than a governing atmospheric equation.

## Research Roadmap

- [x] Meteorological data acquisition and preprocessing
- [x] Exploratory data analysis
- [x] Persistence baseline
- [x] Neural network forecasting
- [x] Temporal feature engineering
- [x] Temperature-tendency learning
- [x] Physically motivated feature engineering
- [x] Physical feature correlation analysis
- [ ] Multicollinearity and feature contribution analysis
- [ ] Empirical temperature-tendency modeling
- [ ] Hybrid physics-ML residual learning
- [ ] Physics-guided loss formulation
- [ ] Ablation studies and stronger baseline comparisons
- [ ] Seasonal and geographical generalization

## Tech Stack

 <p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" />
  <img src="https://img.shields.io/badge/Open--Meteo_API-2389DA?style=flat-square&logoColor=white" />
</p>


## Current Status and Limitations

This project is an ongoing independent research investigation.

Current experiments are limited to single-location, one-hour-ahead temperature forecasting using historical meteorological data. Further controlled experiments are required to isolate the contribution of temperature-tendency learning, target standardization and physical priors.

The hybrid physics-ML model is currently under development.


