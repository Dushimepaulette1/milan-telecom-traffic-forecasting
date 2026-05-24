# Milan Telecom Traffic Forecasting

Time series analysis and forecasting of mobile network traffic 
in Milan, Italy using ARIMA, MLP, and LSTM models.

## Dataset

The original dataset was released by Telecom Italia Mobile (TIM) 
and is available at:
- Traffic data: https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/EGZHFV
- Grid data: https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/QJWLFU

A pre-processed version of the dataset is included in the `data/` 
folder as `cleaned_telecom_data_full.parquet`.

## Requirements

Install the required libraries using pip:

pip install pandas numpy matplotlib seaborn scikit-learn 
statsmodels tensorflow pyarrow psutil

## How to Run

### Option 1: Run on Kaggle (Recommended)

1. Go to https://www.kaggle.com and create a free account
2. Create a new notebook
3. Upload `notebook.ipynb`
4. Upload `cleaned_telecom_data_full.parquet` as a dataset
5. Update the parquet file path in Cell 10 to match your dataset path
6. Run all cells from top to bottom

### Option 2: Run Locally on Windows, Linux, or macOS

Step 1: Clone the repository

git clone https://github.com/YOUR_USERNAME/milan-telecom-traffic-forecasting
cd milan-telecom-traffic-forecasting

Step 2: Install Python 3.10 or higher
Download from https://www.python.org/downloads/

Step 3: Install required libraries

pip install pandas numpy matplotlib seaborn scikit-learn statsmodels tensorflow pyarrow psutil jupyter

Step 4: Launch Jupyter Notebook

jupyter notebook

Step 5: Open notebook.ipynb in your browser

Step 6: Update the data path
In Cell 10 (the reload cell), change the parquet path to:

df_agg = pd.read_parquet('data/cleaned_telecom_data_full.parquet')

Step 7: Run all cells from top to bottom

## Project Structure

notebook.ipynb                     - Main analysis notebook
data/
  cleaned_telecom_data_full.parquet - Pre-processed traffic dataset
README.md                          - This file

## Models Implemented

- ARIMA (2,0,2): Classical statistical model
- MLP (128, 64 hidden units): Multilayer Perceptron
- LSTM (64, 32 units): Long Short-Term Memory network

## Test Period

All models are evaluated on December 16 to 22, 2013 
as required by the assignment.

## Results Summary

Area 5161 (Highest Traffic):
  ARIMA: MAPE = 227.25%
  MLP:   MAPE = 15.14% (Best)
  LSTM:  MAPE = 22.98%

Area 4159:
  ARIMA: MAPE = 73.84%
  MLP:   MAPE = 7.32%
  LSTM:  MAPE = 6.70% (Best)

Area 4556:
  ARIMA: MAPE = 52.38%
  MLP:   MAPE = 6.74%
  LSTM:  MAPE = 6.32% (Best)

## Hardware Used

Platform: Kaggle Notebook (cloud-based)
RAM: 31.35 GB
GPU: Not available (CPU only)
Python: 3.10

## References

Barlacchi et al., A multi-source dataset of urban life in the 
city of Milan and the Province of Trentino, Scientific Data, 2015.
https://doi.org/10.1038/sdata.2015.55