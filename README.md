## How to Run

### Option 1: Run on Kaggle (Recommended)

1. Go to https://www.kaggle.com and create a free account
2. Create a new notebook and upload notebook.ipynb
3. Add the raw dataset from Harvard Dataverse as input:
   https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/EGZHFV
4. Update the base_path variable in Cell 3 to point to your dataset
5. Run all cells from top to bottom
6. The cleaned parquet file will be generated automatically by Cell 9

### Option 2: Run Locally on Windows, Linux, or macOS

Step 1: Clone this repository
git clone https://github.com/Dushimepaulette1/milan-telecom-traffic-forecasting

Step 2: Install Python 3.10 or higher from https://www.python.org

Step 3: Install required libraries
pip install pandas numpy matplotlib seaborn scikit-learn
pip install statsmodels tensorflow pyarrow psutil jupyter

Step 4: Download the raw data from Harvard Dataverse
https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/EGZHFV
Place the downloaded txt files in a folder called data/raw/

Step 5: Open the notebook
jupyter notebook notebook.ipynb

Step 6: Update the base_path in Cell 3 to point to your data/raw/ folder

Step 7: Run all cells from top to bottom.
Cell 9 will automatically generate the cleaned dataset.
The full pipeline takes approximately 30-40 minutes on a standard computer.
