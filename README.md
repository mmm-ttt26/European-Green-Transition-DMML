# Data Mining and Machine Learning for European Green Transition and Greenhouse Gas Emission Analysis

**Author:** Meltem Taskin Cetinkaya  
**Programme:** MSc in Data Analytics  
**Institution:** National College of Ireland  
**Module:** Data Mining and Machine Learning  
**Year:** 2026

## Project Overview

This project investigates Europe's green transition and greenhouse gas emissions using data mining and machine learning techniques. Two datasets, KOHESIO and EDGAR, were analysed separately following the CRISP-DM methodology.

## Datasets

- KOHESIO – European environmental projects.
- EDGAR – Regional and sectoral greenhouse gas emissions.

Data sources and download instructions are provided in the `raw data` folder.

## Applied Methods

- TF-IDF and Logistic Regression
- K-Means Clustering
- Ridge Regression
- Random Forest Regression
- Feature Importance Analysis

## Repository Structure

- `kohesio_data.ipynb` – Environmental project classification.
- `edgar_data.ipynb` – Emission analysis, clustering and forecasting.
- `raw data/` – Input datasets and data acquisition instructions.


## Running the Project

1. Download or clone this repository.
2. Obtain the KOHESIO datasets by following the instructions in the `raw data` folder.
3. Ensure that all required datasets are located in the `raw data` folder.
4. Open a terminal in the main project folder and install the required Python libraries using:

   `pip install -r requirements.txt`

5. Launch Jupyter Notebook using:

   `jupyter notebook`

6. Open the following notebooks and run all cells in sequential order:

   - `kohesio_data.ipynb`
   - `edgar_data.ipynb`

## Key Findings

- Text classification achieved 88.83% test accuracy.
- TF-IDF input features were reduced by 81.78% while maintaining classification performance.
- K-Means identified three emission profiles across 231 European NUTS-2 regions.
- Ridge Regression achieved a 4.21% RMSE improvement over the Persistence Baseline.
- The previous year's emission value accounted for 99.08% of the Random Forest feature importance.

## Data Sources

- KOHESIO: https://kohesio.ec.europa.eu/en/data
- EDGAR: https://edgar.jrc.ec.europa.eu/dataset_ghg2025_nuts2
