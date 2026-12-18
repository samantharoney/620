# OM 620 - Tools and Technologies for Business Analytics

This repository contains my work for OM 620: Tools and Technologies for Business Analytics at California State University San Marcos. The main focus of this project is **Safety Stock Calculation** using a transaction dataset containing inventory and order information.

The purpose of this project is to examine inventory and order data to determine how much safety stock should be maintained for finished goods that follow a make-to-stock (MTS) inventory policy. The analysis follows a series of steps, beginning with understanding and preparing the transaction data and ending with calculating and evaluating safety stock requirements across different products.

Each step builds on the previous one to prepare the data, identify relevant products, summarize demand patterns, and calculate safety stock at different service levels. The project also compares the standard calculation method with a non-parametric approach to better understand how different methods can affect inventory requirements.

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

The dataset provides the information needed to examine inventory activity and calculate safety stock at the SKU level. The original CSV files used throughout the analysis are included in the repository.

## Project Steps

### Step 1: Understand the Dataset

The first step was to examine the transaction dataset and understand the information available for the analysis. This included reviewing the number of rows and columns, checking data types, and examining the column names. Understanding the dataset helped identify which variables would be important for the safety stock calculations, particularly SKU numbers, stocking types, lead times, and order quantities.

### Step 2: Clean and Prepare the Data

Before performing the analysis, the transaction data needed to be reviewed for data quality issues. These included inconsistent column names, missing values, unusually large lead-time values, and negative unit prices and order quantities.

The initial cleaning process included standardizing column names, examining unusual numerical values, and determining how to handle missing information. We also reviewed which missing values could be retained and which fields were necessary for identifying the products included in the analysis.

### Step 3: Identify Relevant Products and Explore Key Dimensions

After cleaning the data, the next step was to identify the products relevant to the safety stock analysis. The dataset was filtered to include finished goods (FG) that follow a make-to-stock (MTS) inventory policy. This narrowed the analysis to the products appropriate for the safety stock calculations.

Additional exploration was also completed to better understand the filtered dataset. This included examining unique SKUs, manufacturing sites, and divisions, as well as reviewing the highest and lowest order quantities. Country codes were extracted from manufacturing site information to identify the countries represented in the dataset. Total sales value was also calculated using order quantity and unit price.

### Step 4: Prepare the Data for Safety Stock Calculations

Before moving into the calculations, the original transaction dataset was cleaned again using updated decisions based on feedback from the previous analysis. This included correcting lead-time values, converting negative unit prices and order quantities to positive values, and filling missing values with "Unknown."

These adjustments helped create a more consistent dataset for the final calculations. Some of the earlier exploratory steps were not repeated because they were not directly needed for determining safety stock. The focus was on preparing the SKU, order quantity, and lead-time information needed for the next steps.

### Step 5: Summarize Demand and Lead Time by SKU

Once the data was prepared, the filtered transactions were grouped by SKU to better understand demand patterns for each product. Several descriptive statistics were calculated for order quantities, including the minimum, maximum, mean, median, variance, and standard deviation. Average lead time was also calculated for each SKU.

These statistics provided the information needed for the safety stock calculations. In particular, standard deviation helped measure differences in order quantities, while average lead time represented the time needed to replenish each product.

### Step 6: Calculate Safety Stock at Different Service Levels

Using the demand and lead-time statistics, safety stock was calculated for each SKU at three different service levels: 75%, 90%, and 95%.

The standard safety stock formula and corresponding z-scores were used to estimate the additional inventory needed at each service level. Comparing the three levels helped show how higher service expectations affect the amount of safety stock a company may need to maintain.

### Step 7: Evaluate Safety Stock Requirements Across SKUs

After calculating safety stock, the results were examined to better understand inventory requirements across the different products. The analysis focused on the 95% service level and identified the SKUs with the highest and lowest safety stock requirements.

Summary statistics, including the average and median safety stock, were also reviewed to understand how requirements varied across all SKUs. This provided a clearer picture of which products may require more additional inventory to support customer demand.

### Step 8: Compare Normal and Non-Parametric Safety Stock Methods

The final step explored a non-parametric approach to safety stock calculation. Unlike the standard method, which assumes demand follows a normal distribution, the non-parametric method uses empirical quantiles from the actual order quantity data.

The results from both methods were compared at the 95% service level to examine differences in their average, median, and overall distributions. This comparison provided another perspective on estimating inventory needs and showed how the choice of calculation method can affect safety stock requirements across SKUs.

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
