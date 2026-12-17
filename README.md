# OM 620 - Tools and Technologies for Business Analytics

This repository contains my work for OM 620: Tools and Technologies for Business Analytics at California State University San Marcos. The main focus of this project is **Safety Stock Calculation** using a transaction dataset containing inventory and order information.

The project follows a series of steps, beginning with understanding and cleaning the transaction data and ending with calculating and evaluating safety stock requirements for different service levels. The goal is to prepare the data for analysis, identify the products that require safety stock calculations, and compare different methods for estimating inventory needs.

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

The transaction dataset contains 760,460 transactions and 9 columns related to inventory and orders. These include SKU numbers, inventory types, stocking types, lead times, unit prices, manufacturing sites, division codes, transaction dates, and order quantities.

The dataset provides the information needed to examine inventory activity and calculate safety stock at the SKU level. The repository includes the original CSV files used throughout the analysis.

## Project Steps

### Step 1: Understand the Dataset

The first step was to examine the transaction dataset and understand the information available for the analysis. This included reviewing the number of rows and columns, checking data types, and examining the column names. Understanding the dataset helped identify which variables would be important for the safety stock calculations, particularly SKU numbers, stocking types, lead times, and order quantities.

### Step 2: Clean and Prepare the Data

Before calculating safety stock, the transaction data needed to be cleaned. Several data quality issues were identified, including inconsistent column names, missing values, unusually large lead-time values, and negative unit prices and order quantities.

The cleaning process included standardizing column names, correcting lead-time values, converting negative unit prices and order quantities to positive values, and filling missing values with "Unknown." These changes helped create a more consistent dataset for the inventory analysis.

### Step 3: Identify the Relevant Products

After cleaning the data, the next step was to identify the products relevant to the safety stock analysis. The dataset was filtered to include finished goods (FG) and make-to-stock (MTS) products. This narrowed the analysis to the inventory items that were appropriate for the safety stock calculations.

The filtered data was then used to examine the number of unique SKUs and prepare the information for SKU-level analysis.

### Step 4: Calculate Safety Stock

Once the relevant products were identified, the data was grouped by SKU to calculate important demand statistics. These included minimum, maximum, mean, median, variance, and standard deviation of order quantities. Average lead time was also calculated for each SKU.

Safety stock was then calculated at three different service levels: 75%, 90%, and 95%. The calculations used the standard normal distribution to determine the appropriate z-scores for each service level. Comparing these levels helped show how higher service expectations affect the amount of inventory a company needs to keep available.

### Step 5: Evaluate the Safety Stock Results

After calculating safety stock for each SKU, the results were examined to better understand the inventory requirements across the products. The analysis identified the SKUs with the highest and lowest safety stock requirements and calculated the average safety stock across all SKUs at the 95% service level.

This step helped evaluate how safety stock requirements vary between products and how much additional inventory may be needed to support a higher service level.

### Step 6: Compare Calculation Methods

The final step explored a non-parametric approach to safety stock calculation. This method uses empirical quantiles from the actual order quantity data rather than relying on the normal distribution assumption.

The results were compared with the standard safety stock calculations to examine how the two approaches differ. This provided another way to estimate inventory needs and consider how the choice of calculation method can affect safety stock requirements.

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
