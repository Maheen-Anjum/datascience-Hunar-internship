# Food Data Cleaning Project

This project demonstrates data cleaning and preprocessing using Python, Pandas, and Jupyter Notebook. The dataset used is `food_coded.csv`.

## Features
- Handling missing values
- Filling numerical values using mean and median
- Filling categorical values using mode
- Removing duplicate rows
- Removing duplicate columns
- Exporting cleaned dataset

## Technologies Used
- Python
- Pandas
- NumPy
- Jupyter Notebook

## Dataset
The project uses the `food_coded.csv` dataset for preprocessing and cleaning operations.

## Output
A cleaned dataset named `cleaned_food_data.csv` is generated after preprocessing.

## How to Run
1. Open Jupyter Notebook
2. Load the dataset:
   ```python
   import pandas as pd
   df = pd.read_csv("food_coded.csv")