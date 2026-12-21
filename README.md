# Salesforce Analysis - By Attaluri Keerthi
# Tools: Python, Pandas, Matplotlib, Power BI

import pandas as pd
import matplotlib.pyplot as plt

# Sample Salesforce Data
data = {
    'Month': ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun'],
    'Sales': [120, 150, 135, 180, 210, 240],
    'Customers': [80, 95, 90, 120, 140, 160],
    'Satisfaction': [88, 90, 85, 92, 95, 97]
}

df = pd.DataFrame(data)

# 1. Data Cleaning - Check missing values
print("Missing Values:")
print(df.isnull().sum())

# 2. Basic Analysis
print("\nTotal Sales:", df['Sales'].sum())
print("Average Sales:", df['Sales'].mean())
print("Best Month:", df.loc[df['Sales'].idxmax(), 'Month'])

# 3. Growth Calculation
df['Growth %'] = df['Sales'].pct_change() * 100
print("\nMonthly Growth:")
print(df[['Month', 'Sales', 'Growth %']])

# 4. Visualization - Monthly Sales Chart
plt.figure(figsize=(8, 4))
plt.bar(df['Month'], df['Sales'], color='#0A66C2')
plt.title('Monthly Sales - Salesforce Analysis')
plt.xlabel('Month')
plt.ylabel('Sales (K)')
plt.savefig('sales_chart.png')
plt.show()

print("\nAnalysis Done! Dashboard created in Power BI.")
