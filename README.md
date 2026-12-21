DataCo Supply Chain: Exploratory Data Analysis
An exploratory data analysis (EDA) of the DataCo Smart Supply Chain dataset using Python, Pandas, Matplotlib and Seaborn.
Dataset
Source: DataCo Smart Supply Chain for Big Data Analysis on Kaggle
Size: 180,519 rows and 53 columns (65,752 unique orders, 20,652 customers)
Period: January 2015 to January 2018
What it contains: customer orders, products, sales, profit, shipping and delivery details
Note: each row is one order item, not one order.
The dataset file is not included in this repo because of its size. Download it from the Kaggle link above.
Questions I wanted to answer
How often are deliveries late, and which shipping modes are the worst?
Which product categories and markets drive sales and profit?
Are there loss-making orders, and how big is the problem?
How do sales change over time?
What I did
Checked the structure of the data: shape, data types, memory usage and duplicates
Analysed missing values with a table, a bar chart and a heatmap, then dropped empty or unneeded columns
Calculated summary statistics and outliers for the numeric columns
Looked at value counts for the key categorical columns
Created 7 visualisations, each followed by my interpretation
Summarised the main findings
Key findings
Over half of all deliveries are late (98,977 of 180,519), and First Class is the worst at 95.3%.
18.7% of order items lose money, so profit is much less predictable than sales.
Fishing leads total sales, even though Cleats has the most order items.
Sales are stable for nearly three years and then fall sharply from late 2017.
Europe and LATAM are the strongest markets.
Limitations
Each row is an order item, not an order.
Product names don't always match their category.
The cause of the late 2017 drop in sales is unknown.
Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab
How to run
Download the dataset from Kaggle.
Open dataco_eda.ipynb in Google Colab or Jupyter Notebook.
Upload the CSV file and update the file path in the first code cell if needed.
Run all cells from top to bottom.
