# Jakarta Air Pollution (ISPU) Prediction

This repository contains a machine learning pipeline for analyzing and predicting the Air Pollution Standard Index (ISPU - *Indeks Standar Pencemar Udara*) in DKI Jakarta. The dataset used in this project is sourced from **Satu Data Jakarta**.

## Project Overview

The core objective is to classify daily air quality categories (e.g., 'BAIK', 'SEDANG', 'TIDAK SEHAT') for different monitoring stations across Jakarta. The pipeline utilizes historical ISPU metrics, meteorological data, and calendar events to understand the temporal behavior of air quality.

## Repository Structure

- `eda_ispu.ipynb`: Exploratory Data Analysis (EDA) of raw ISPU records from 2010 to 2025. Covers data quality checks, temporal patterns, and critical pollutant analysis.
- `preprocessing_ispu.ipynb`: Data cleaning and preprocessing pipeline. Merges ISPU readings with external datasets and produces the clean data table, `ispu_preprocessed.csv`.
- `train.ipynb`: Machine learning model training, tracking metrics like F1 Score, plotting confusion matrices, and feature analysis.
- `evaluate_test.ipynb`: Final evaluation of the trained model, analyzing prediction errors on test data.
- `datasets/`: Directory containing all raw and intermediate datasets including:
  - Raw ISPU data (`ISPU`)
  - Daily weather data (`cuaca-harian`)
  - National holiday data (`libur-nasional`)
  - Final merged dataset (`ispu_preprocessed.csv`)
- `sample_submission.csv` / `submission_final.csv`: Prediction templates and the final outputs of the model.
- `concrete.csv`: Supplementary data used in the analysis/training.

## Data Sources

All training and evaluation data is publicly available through the Indonesian government's portal [Satu Data Jakarta](https://satudata.jakarta.go.id/) / Jakarta Open Data, providing localized, robust, and historical air quality records directly out of the DKI Jakarta province.

## Run Instructions

To reproduce the methodology described:
1. Clone the repository and ensure all raw CSV datasets are placed in the appropriate raw data subdirectories inside `datasets/`.
2. Run `eda_ispu.ipynb` to understand data statistics.
3. Run `preprocessing_ispu.ipynb` to clean the raw data and generate the unified records.
4. Run `train.ipynb` to fit and evaluate the predictive models.
5. Run `evaluate_test.ipynb` to gauge model correctness on holdout data and produce final test predictions (`submission_final.csv`).
