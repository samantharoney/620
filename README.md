# OM 620 – Tools and Technologies for Business Analytics

This repository contains my work for OM 620: Tools and Technologies for Business Analytics at California State University San Marcos. It combines Assignments 1 and 2, which use a transaction dataset to explore data cleaning, inventory analysis, and safety stock calculations using Python.

## Repository Structure

```text
om-620-github/
├── data/
│   ├── assignment 1/
│   ├── assignment 2/
│   ├── meta_data.csv
│   └── transaction_data.csv
├── notebooks/
│   ├── Assignment_1.ipynb
│   ├── assignment_2.ipynb
│   └── OM620_Assignments_1_and_2.ipynb
├── LICENSE
└── README.md
```

## Dataset

The dataset contains 760,460 transactions and 9 columns related to inventory and orders. The data includes SKU numbers, inventory types, stocking types, lead times, unit prices, manufacturing sites, division codes, transaction dates, and order quantities.

The repository includes the original CSV files used for both assignments. The two assignments use identical copies of the transaction and metadata files.

## Assignment 1 – Data Cleaning

The first assignment focused on exploring the transaction dataset and identifying data quality issues. The work included inspecting the dataset, reviewing column names and data types, and identifying incorrect or missing values.

Some of the issues identified included inconsistent column naming, unusually large lead-time values, negative unit prices, missing information, and negative order quantities. The assignment focused on preparing the data for further analysis.

## Assignment 2 – Safety Stock Calculation

The second assignment builds on the first assignment and uses the transaction data to calculate safety stock requirements.

The data cleaning process was updated based on feedback from Assignment 1. This included correcting lead times, converting negative unit prices and order quantities to positive values, and filling missing values with "Unknown."

The analysis then focuses on the transactions needed for safety stock calculations and compares safety stock results using different approaches, including a non-parametric analysis.

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/samantharoney/620.git
   ```

2. Install the required Python packages:

   ```bash
   pip install pandas numpy scipy jupyter
   ```

3. Open `notebooks/OM620_Assignments_1_and_2.ipynb` in Jupyter Notebook or VS Code.

4. Run the notebook cells from top to bottom.

Make sure to keep the `data` and `notebooks` folders in their current locations so the notebook can access the CSV files.