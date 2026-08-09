# Diwali Sales Analysis

A data analysis project exploring customer purchasing behavior during the Diwali festive season, using Python and pandas to uncover patterns across demographics, regions, and product categories.

## Problem Statement

Analyze the Diwali sales dataset to identify customer purchasing behavior across demographics (age, gender, marital status, occupation, and region) and product categories. The goal is to discover key patterns that can help optimize marketing strategies, improve customer targeting, and maximize sales revenue during festive seasons.

## Dataset

The dataset (`Diwali_Sales_Data.csv`) contains customer and transaction-level records with the following key columns:

| Column | Description |
|---|---|
| User_ID | Unique identifier for each customer |
| Cust_name | Name of the customer |
| Product_ID | Unique identifier for the purchased product |
| Gender | Gender of the customer (M/F) |
| Age Group | Age group category (e.g., 0-17, 18-25, 26-35) |
| Age | Exact age of the customer |
| Marital_Status | 0 = Single, 1 = Married |
| State | State from which the purchase was made |
| Zone | Regional zone of India (e.g., Western, Southern) |
| Occupation | Profession of the customer |
| Product_Category | Category of purchased product |
| Orders | Number of orders made |
| Amount | Total purchase amount |

The `Status` and `unnamed1` columns were empty/irrelevant and dropped during cleaning.

## Objectives

1. Identify which age groups and gender contribute most to sales.
2. Determine the most profitable states/zones for Diwali sales.
3. Find top-performing occupations and their buying capacity.
4. Highlight best-selling product categories.
5. Provide insights for targeted marketing campaigns.

## Tools & Libraries

- Python 3
- pandas
- Jupyter Notebook

## Repository Structure

```
├── Diwali_Sales_Data.csv          # Raw dataset
├── Diwali_Sales_Analysis.ipynb    # Jupyter notebook with full analysis
├── Diwali_Sales_Analysis.pdf      # Problem statement & column reference
├── Diwali_Sales_Project_Overview.pdf  # Summary report with findings
└── README.md
```

## Key Findings

- **Gender & Age:** Female customers contributed significantly more to total sales than male customers, roughly 2.3x higher.
- **States & Zones:** Uttar Pradesh is the top-performing state; the Central zone alone generates more than double the sales of the Northern zone.
- **Occupations:** IT Sector leads in total revenue, while Government employees show the highest average spend per order.
- **Product Categories:** Food, Clothing & Apparel, and Electronics & Gadgets are the top revenue-driving categories.

Full details and marketing recommendations are available in `Diwali_Sales_Project_Overview.pdf`.

## How to Run

1. Clone this repository.
2. Install dependencies:
   ```
   pip install pandas jupyter
   ```
3. Launch the notebook:
   ```
   jupyter notebook Diwali_Sales_Analysis.ipynb
   ```
4. Run all cells to reproduce the analysis.

## Author

Prabhnoor Basra
