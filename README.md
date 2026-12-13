# Superstore Sales & Business Performance Analysis

An Exploratory Data Analysis (EDA) project focused on analyzing retail sales, profitability, product performance, customer segments, and regional business trends using Python.

## Project Overview

The objective of this project is to analyze a retail Superstore dataset and identify meaningful business insights from sales and profit data.

Through data cleaning, exploratory data analysis, and visualization, this project investigates business performance, identifies loss-making areas, and provides data-driven recommendations to support better business decisions.

## Project Objectives

- Analyze overall sales and profit performance.
- Identify the most profitable and loss-making product categories.
- Understand regional and state-wise business performance.
- Investigate the relationship between discounts and profitability.
- Analyze monthly and seasonal sales trends.
- Generate actionable business recommendations.

## Tools & Technologies

- **Python** – Core programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Jupyter Notebook** – Development environment

## Dataset

**Dataset:** Sample Superstore

- Total records: 9,994
- Total original columns: 21
- Data type: Retail sales and transaction data

The dataset contains information about orders, customers, products, sales, discounts, shipping, and profits.

## Project Workflow

1. **Data Loading:** Imported the dataset using Pandas.
2. **Data Understanding:** Examined dataset structure, dimensions, data types, and statistical summaries.
3. **Data Cleaning:** Checked missing values, duplicate records, inconsistent formatting, and data types.
4. **Feature Engineering:** Created additional analytical features, including shipping duration.
5. **Exploratory Data Analysis:** Investigated sales, profit, discounts, products, regions, and time-based trends.
6. **Data Visualization:** Created charts to identify patterns and business trends.
7. **Business Insights:** Interpreted analytical findings and developed recommendations.

## Key Business Findings

The analysis revealed several important findings:

| Metric | Result |
|---|---:|
| Total Sales | $2,297,201 |
| Total Profit | $286,397 |
| Overall Profit Margin | 12.47% |
| Furniture Profit Margin | Approximately 2.5% |
| Loss from Tables | Approximately -$17,725 |
| Loss from Texas | Approximately -$25,729 |

### Important Insights

- **Discounts and Profitability:** Order lines with discounts above 30% were associated with substantial combined losses of approximately $135,376.
- **Product Performance:** Furniture had a relatively low profit margin compared with other product categories.
- **Loss-Making Products:** The Tables sub-category recorded a loss of approximately $17,725.
- **Regional Performance:** The West region achieved a higher profit margin than the Central region.
- **State-Level Performance:** Ten states collectively recorded losses of approximately $98,247.
- **Seasonal Trends:** November recorded the highest monthly sales, approximately $352,461 across the dataset's four-year period.

*Note: These are descriptive findings from the dataset. Associations between discounts and losses do not, by themselves, establish causation.*

## Business Recommendations

Based on the analysis:

1. Review high-discount orders and establish more effective discount policies.
2. Investigate the profitability of the Furniture category, particularly Tables.
3. Analyze loss-making states to identify operational and pricing issues.
4. Focus on products and regions with stronger profit margins.
5. Use seasonal sales patterns to improve inventory and marketing planning.

## Repository Structure

```text
Superstore-Sales-Analysis/
│
├── README.md
├── Sample - Superstore.csv
└── Superstore_Analysis.ipynb
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Open the Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `Superstore_Analysis.ipynb`.
5. Ensure the notebook's CSV file path points to `Sample - Superstore.csv` in your downloaded project folder.
6. Run the notebook cells sequentially.

## Learning Outcomes

Through this project, I gained practical experience in:

- Data cleaning and preprocessing.
- Exploratory Data Analysis (EDA).
- Data manipulation using Pandas and NumPy.
- Data visualization using Matplotlib and Seaborn.
- Business problem analysis.
- Interpreting data and communicating actionable insights.

## Author

**Ommdx**

GitHub: [@ommdx](https://github.com/ommdx)

---

If you find this project useful, feel free to explore the notebook and share your feedback.

**Thank you for visiting!**
