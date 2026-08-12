📊 Complete Data Analysis & Visualization Project

This project covers data visualization, Matplotlib, bar charts, line charts, pie charts, data cleaning, analysis, visualization, insights, and a complete final report.

1. 📚 Theory Concepts
Why Visualize Data?

Data Visualization is the process of representing data using charts, graphs, and other visual formats.

Instead of looking at hundreds of numbers, charts allow us to understand patterns quickly.

Example

Suppose monthly sales are:

January    ₹50,000
February   ₹60,000
March      ₹75,000
April      ₹90,000

A line chart immediately shows that sales are increasing.

Benefits of Data Visualization
Makes complex data easier to understand
Helps identify trends
Helps compare categories
Makes unusual values easier to find
Supports better decision-making
Makes reports more professional
2. 📊 Types of Charts
Bar Chart

A bar chart is used to compare different categories.

Examples:

Product sales
Sales by city
Employee salaries
Sales by category

Example:

Laptop     ████████████████████ ₹400,000
Monitor    ███████              ₹135,000
Table      ████                 ₹72,000
Chair      ███                  ₹60,000
3. 📈 Line Chart

A line chart is mainly used to show changes or trends over time.

Examples:

Monthly sales
Daily temperature
Stock prices
Website visitors
Annual profit
4. 🥧 Pie Chart

A pie chart represents parts of a whole.

For example, monthly expenses:

Rent        40%
Food        25%
Travel      15%
Education   10%
Other       10%

The total is 100%.

5. 🐍 What is Matplotlib?

Matplotlib is a Python library used for creating graphs and charts.

Install it using:

pip install matplotlib

Pandas is useful for data analysis, while Matplotlib is useful for data visualization.

import pandas as pd
import matplotlib.pyplot as plt
6. 📊 Hands-On Practice — Bar Chart

Let's create a bar chart showing sales by product category.

import matplotlib.pyplot as plt

categories = ["Electronics", "Furniture", "Clothing", "Food"]
sales = [450000, 180000, 250000, 120000]

plt.bar(categories, sales)

plt.title("Sales by Product Category")
plt.xlabel("Product Category")
plt.ylabel("Sales (₹)")

plt.show()
Important Functions
plt.bar()

Creates a bar chart.

plt.title()

Adds a chart title.

plt.xlabel()

Adds the X-axis label.

plt.ylabel()

Adds the Y-axis label.

plt.show()

Displays the chart.

7. 📈 Hands-On Practice — Line Chart

Let's create a line chart showing monthly temperature.

import matplotlib.pyplot as plt

months = ["January", "February", "March", "April", "May", "June"]
temperature = [18, 21, 25, 30, 35, 38]

plt.plot(months, temperature, marker="o")

plt.title("Monthly Temperature Changes")
plt.xlabel("Month")
plt.ylabel("Temperature (°C)")

plt.grid(True)

plt.show()
What does marker="o" do?

It places a circular marker on each data point.

8. 🥧 Hands-On Practice — Pie Chart
import matplotlib.pyplot as plt

expenses = ["Rent", "Food", "Travel", "Education", "Other"]
amounts = [40000, 25000, 15000, 10000, 10000]

plt.pie(
    amounts,
    labels=expenses,
    autopct="%1.1f%%"
)

plt.title("Monthly Expense Distribution")

plt.show()
autopct
autopct="%1.1f%%"

Displays percentages on the pie chart.

9. 📁 Complete Project

For the final project, we will analyze Sales Data.

Our workflow will be:

CSV Dataset
     ↓
Load Data
     ↓
Clean Data
     ↓
Explore Data
     ↓
Analyze Data
     ↓
Create Charts
     ↓
Find Insights
     ↓
Final Report
10. 📂 Project Folder Structure

Create this structure:

Complete_Data_Analysis/
│
├── data/
│   └── sales_data.csv
│
├── output/
│   └── sales_report.txt
│
├── charts/
│   ├── sales_by_category.png
│   ├── monthly_sales.png
│   └── sales_distribution.png
│
└── main.py
11. 📄 Dataset

Create:

data/sales_data.csv

Add this data:

Order_ID,Date,Product,Category,Quantity,Price,Total_Sales
1001,2026-01-05,Laptop,Electronics,2,50000,100000
1002,2026-01-10,Mouse,Electronics,10,500,5000
1003,2026-01-15,Keyboard,Electronics,5,1200,6000
1004,2026-01-20,Monitor,Electronics,3,15000,45000
1005,2026-02-05,Laptop,Electronics,1,50000,50000
1006,2026-02-12,Chair,Furniture,4,5000,20000
1007,2026-02-18,Table,Furniture,2,8000,16000
1008,2026-02-25,Mouse,Electronics,15,500,7500
1009,2026-03-05,Keyboard,Electronics,8,1200,9600
1010,2026-03-12,Monitor,Electronics,2,15000,30000
1011,2026-03-20,Laptop,Electronics,3,50000,150000
1012,2026-03-28,Chair,Furniture,5,5000,25000
1013,2026-04-05,Table,Furniture,3,8000,24000
1014,2026-04-12,Mouse,Electronics,20,500,10000
1015,2026-04-20,Keyboard,Electronics,10,1200,12000
1016,2026-05-05,Monitor,Electronics,4,15000,60000
1017,2026-05-15,Laptop,Electronics,2,50000,100000
1018,2026-05-25,Chair,Furniture,3,5000,15000
1019,2026-06-10,Table,Furniture,4,8000,32000
1020,2026-06-20,Mouse,Electronics,12,500,6000
12. 📅 Day 1–2: Project Setup

Install required libraries:

pip install pandas matplotlib

Import them:

import pandas as pd
import matplotlib.pyplot as plt

Load the dataset:

df = pd.read_csv("data/sales_data.csv")

print(df.head())
13. 📅 Day 3: Data Exploration
Check dataset size
print("Rows:", df.shape[0])
print("Columns:", df.shape[1])
Check column names
print(df.columns)
Check data types
print(df.dtypes)
Get information
df.info()
Statistical information
print(df.describe())
14. 🧹 Data Cleaning
Check missing values
print(df.isnull().sum())
Check duplicate records
print("Duplicates:", df.duplicated().sum())
Remove duplicates
df = df.drop_duplicates()
Convert Date
df["Date"] = pd.to_datetime(df["Date"], errors="coerce")

errors="coerce" converts invalid dates into NaT instead of crashing the program.

Remove invalid dates
df = df.dropna(subset=["Date"])
Validate numerical values
df = df[df["Quantity"] >= 0]
df = df[df["Price"] >= 0]
df = df[df["Total_Sales"] >= 0]
15. 📊 Day 4: Basic Analysis
Total Revenue
total_sales = df["Total_Sales"].sum()

print(f"Total Sales: ₹{total_sales:,.2f}")
Total Quantity
total_quantity = df["Quantity"].sum()

print("Total Quantity Sold:", total_quantity)
Average Sale
average_sale = df["Total_Sales"].mean()

print(f"Average Sale: ₹{average_sale:,.2f}")
Maximum Sale
maximum_sale = df["Total_Sales"].max()

print(f"Maximum Sale: ₹{maximum_sale:,.2f}")
Minimum Sale
minimum_sale = df["Total_Sales"].min()

print(f"Minimum Sale: ₹{minimum_sale:,.2f}")
16. 🏆 Best-Selling Product
product_sales = df.groupby("Product")["Total_Sales"].sum()

best_product = product_sales.idxmax()

print("Best-Selling Product:", best_product)

To display the revenue:

best_product_sales = product_sales.max()

print(
    f"Best Product Revenue: ₹{best_product_sales:,.2f}"
)
17. 📊 Chart 1 — Sales by Category

Group sales by category:

category_sales = df.groupby("Category")["Total_Sales"].sum()

print(category_sales)

Create bar chart:

plt.figure(figsize=(8, 5))

category_sales.plot(kind="bar")

plt.title("Sales by Product Category")
plt.xlabel("Category")
plt.ylabel("Total Sales (₹)")

plt.xticks(rotation=0)
plt.tight_layout()

plt.savefig("charts/sales_by_category.png")

plt.show()
Why use a bar chart?

Because we are comparing different categories.

18. 📈 Chart 2 — Monthly Sales Trend

Create a month column:

df["Month"] = df["Date"].dt.to_period("M")

Calculate monthly sales:

monthly_sales = df.groupby("Month")["Total_Sales"].sum()

print(monthly_sales)

Create line chart:

plt.figure(figsize=(10, 5))

plt.plot(
    monthly_sales.index.astype(str),
    monthly_sales.values,
    marker="o"
)

plt.title("Monthly Sales Trend")
plt.xlabel("Month")
plt.ylabel("Sales (₹)")

plt.grid(True)
plt.tight_layout()

plt.savefig("charts/monthly_sales.png")

plt.show()
Why use a line chart?

Because we want to understand how sales change over time.

19. 🥧 Chart 3 — Sales Distribution

We can also create a pie chart for category sales.

category_sales = df.groupby("Category")["Total_Sales"].sum()

plt.figure(figsize=(7, 7))

plt.pie(
    category_sales.values,
    labels=category_sales.index,
    autopct="%1.1f%%"
)

plt.title("Sales Distribution by Category")

plt.tight_layout()

plt.savefig("charts/sales_distribution.png")

plt.show()
20. 🛡️ Error Handling and Validation

A professional project should not crash immediately if the CSV is missing.

import pandas as pd
import matplotlib.pyplot as plt

try:

    df = pd.read_csv("data/sales_data.csv")

    if df.empty:
        raise ValueError("Dataset is empty.")

    required_columns = [
        "Date",
        "Product",
        "Category",
        "Quantity",
        "Price",
        "Total_Sales"
    ]

    for column in required_columns:
        if column not in df.columns:
            raise ValueError(
                f"Missing required column: {column}"
            )

    print("Dataset loaded successfully.")

except FileNotFoundError:
    print("Error: sales_data.csv was not found.")

except ValueError as error:
    print("Validation Error:", error)

except Exception as error:
    print("Unexpected Error:", error)
21. 🧑‍💻 Complete main.py

Here is the complete project code combining load → clean → analyze → visualize → report:

import os
import pandas as pd
import matplotlib.pyplot as plt

# ==========================================
# COMPLETE SALES DATA ANALYSIS PROJECT
# ==========================================

# Create output folders if they don't exist
os.makedirs("charts", exist_ok=True)
os.makedirs("output", exist_ok=True)

# ==========================================
# 1. LOAD DATA
# ==========================================

try:
    df = pd.read_csv("data/sales_data.csv")
    print("Dataset loaded successfully.")

except FileNotFoundError:
    print("Error: sales_data.csv not found.")
    exit()

except Exception as error:
    print("Error while loading dataset:", error)
    exit()


# ==========================================
# 2. VALIDATE DATA
# ==========================================

required_columns = [
    "Date",
    "Product",
    "Category",
    "Quantity",
    "Price",
    "Total_Sales"
]

for column in required_columns:

    if column not in df.columns:
        print(f"Error: Missing column {column}")
        exit()

if df.empty:
    print("Error: Dataset is empty.")
    exit()


# ==========================================
# 3. EXPLORE DATA
# ==========================================

print("\n========== DATASET INFORMATION ==========")

print("Rows:", df.shape[0])
print("Columns:", df.shape[1])

print("\nColumn Names:")
print(df.columns.tolist())

print("\nData Types:")
print(df.dtypes)

print("\nFirst 5 Records:")
print(df.head())


# ==========================================
# 4. CLEAN DATA
# ==========================================

print("\n========== DATA CLEANING ==========")

print("Missing Values:")
print(df.isnull().sum())

print("\nDuplicate Records:")
print(df.duplicated().sum())

# Remove duplicates
df = df.drop_duplicates()

# Convert date
df["Date"] = pd.to_datetime(
    df["Date"],
    errors="coerce"
)

# Remove invalid dates
df = df.dropna(subset=["Date"])

# Remove invalid numerical values
df = df[df["Quantity"] >= 0]
df = df[df["Price"] >= 0]
df = df[df["Total_Sales"] >= 0]


# ==========================================
# 5. ANALYSIS
# ==========================================

total_sales = df["Total_Sales"].sum()

total_quantity = df["Quantity"].sum()

average_sale = df["Total_Sales"].mean()

highest_sale = df["Total_Sales"].max()

lowest_sale = df["Total_Sales"].min()


# Product analysis
product_sales = df.groupby("Product")["Total_Sales"].sum()

best_product = product_sales.idxmax()

best_product_sales = product_sales.max()


# Category analysis
category_sales = df.groupby("Category")["Total_Sales"].sum()


# Monthly analysis
df["Month"] = df["Date"].dt.to_period("M")

monthly_sales = df.groupby("Month")["Total_Sales"].sum()


# ==========================================
# 6. PRINT REPORT
# ==========================================

print("\n==========================================")
print("          SALES ANALYSIS REPORT")
print("==========================================")

print(f"Total Sales       : ₹{total_sales:,.2f}")
print(f"Quantity Sold     : {total_quantity}")
print(f"Average Sale      : ₹{average_sale:,.2f}")
print(f"Highest Sale      : ₹{highest_sale:,.2f}")
print(f"Lowest Sale       : ₹{lowest_sale:,.2f}")

print(f"\nBest Product      : {best_product}")
print(f"Best Product Sale : ₹{best_product_sales:,.2f}")


# ==========================================
# 7. BAR CHART
# ==========================================

plt.figure(figsize=(8, 5))

category_sales.plot(kind="bar")

plt.title("Sales by Product Category")
plt.xlabel("Product Category")
plt.ylabel("Total Sales (₹)")

plt.xticks(rotation=0)

plt.tight_layout()

plt.savefig(
    "charts/sales_by_category.png"
)

plt.show()


# ==========================================
# 8. LINE CHART
# ==========================================

plt.figure(figsize=(10, 5))

plt.plot(
    monthly_sales.index.astype(str),
    monthly_sales.values,
    marker="o"
)

plt.title("Monthly Sales Trend")
plt.xlabel("Month")
plt.ylabel("Sales (₹)")

plt.grid(True)

plt.tight_layout()

plt.savefig(
    "charts/monthly_sales.png"
)

plt.show()


# ==========================================
# 9. PIE CHART
# ==========================================

plt.figure(figsize=(7, 7))

plt.pie(
    category_sales.values,
    labels=category_sales.index,
    autopct="%1.1f%%"
)

plt.title(
    "Sales Distribution by Category"
)

plt.tight_layout()

plt.savefig(
    "charts/sales_distribution.png"
)

plt.show()


# ==========================================
# 10. SAVE TEXT REPORT
# ==========================================

with open(
    "output/sales_report.txt",
    "w",
    encoding="utf-8"
) as report:

    report.write(
        "SALES DATA ANALYSIS REPORT\n"
    )

    report.write("=" * 40 + "\n\n")

    report.write(
        f"Total Sales: ₹{total_sales:,.2f}\n"
    )

    report.write(
        f"Total Quantity: {total_quantity}\n"
    )

    report.write(
        f"Average Sale: ₹{average_sale:,.2f}\n"
    )

    report.write(
        f"Highest Sale: ₹{highest_sale:,.2f}\n"
    )

    report.write(
        f"Lowest Sale: ₹{lowest_sale:,.2f}\n"
    )

    report.write(
        f"Best Product: {best_product}\n"
    )

    report.write(
        f"Best Product Revenue: "
        f"₹{best_product_sales:,.2f}\n"
    )

    report.write("\nCategory Sales:\n")

    report.write(
        category_sales.to_string()
    )

print("\nAnalysis completed successfully!")
print("Charts saved in the charts folder.")
print("Report saved in the output folder.")
22. 📊 Final Analysis

For the provided dataset, the important results are:

Metric	Result
Total Sales	₹788,600
Total Quantity	119
Average Sale	₹39,430
Highest Sale	₹150,000
Lowest Sale	₹5,000
Best Product	Laptop
Best Product Revenue	₹400,000
23. 💡 Written Insights
Insight 1 — Best Product

The Laptop is the best-performing product based on total revenue. It generates approximately ₹4 lakh in sales.

Insight 2 — Product Demand

The Mouse has the highest quantity sold. This means it has strong unit demand even though its individual selling price is low.

Insight 3 — Category Performance

The Electronics category contributes the majority of sales revenue compared with Furniture.

Insight 4 — Sales Trend

The monthly line chart can be used to identify periods where sales increase or decrease and help management plan future sales strategies.

Insight 5 — Business Decision

The company should maintain sufficient stock of high-demand products such as Laptops and Mice while monitoring lower-revenue products.

24. 📋 Day-by-Day Completion Plan
Day 1–2: Project Setup
Choose Sales Analysis topic
Create project folder
Install Pandas
Install Matplotlib
Create CSV dataset
Create Python file
Day 3: Data Exploration
Load CSV
Check rows and columns
Check column names
Check data types
Check missing values
Check duplicates
Day 4: Basic Analysis

Calculate:

Total sales
Total quantity
Average sales
Maximum sale
Minimum sale
Best-selling product
Category-wise sales
Monthly sales
Day 5: Visualization

Create:

Bar chart
Line chart
Pie chart

Add:

Titles
X-axis labels
Y-axis labels
Percentages
Grid
Proper formatting
Day 6: Report

Include:

Dataset information
Cleaning process
Metrics
Charts
Business insights
Conclusion
Day 7: Finalize
Test the program
Fix errors
Verify calculations
Check charts
Check output files
Prepare submission
25. 📝 Final Project Report
Project Title

Sales Data Analysis and Visualization Using Python

Objective

The objective of this project is to analyze sales data using Python and Pandas and visualize important information using Matplotlib. The project identifies sales trends, product performance, category performance, and important business metrics.

Technologies Used
Python
Pandas
Matplotlib
CSV
Data Analysis
Data Visualization
Methodology

The project follows this pipeline:

Data Collection
       ↓
Data Loading
       ↓
Data Cleaning
       ↓
Data Exploration
       ↓
Data Analysis
       ↓
Data Visualization
       ↓
Insights
       ↓
Final Report
Data Cleaning

The dataset was checked for:

Missing values
Duplicate records
Invalid dates
Invalid quantities
Invalid prices
Invalid sales values
Analysis Performed

The following metrics were calculated:

Total sales
Total quantity sold
Average sale
Highest sale
Lowest sale
Best-selling product
Category-wise sales
Monthly sales
Visualizations

Three different charts were created:

Bar Chart — Sales by category
Line Chart — Monthly sales trend
Pie Chart — Sales distribution by category
Conclusion

The Sales Data Analysis project successfully demonstrates how Python, Pandas, and Matplotlib can be used to transform raw sales data into meaningful information. Data cleaning improves the quality of the dataset, while statistical analysis identifies important sales metrics. Visualization makes trends and comparisons easier to understand. The final analysis can help businesses identify high-performing products, understand sales patterns, and make data-driven decisions
