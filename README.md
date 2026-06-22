# Data-Cleaning-Reporting-Automation
import os
import numpy as np
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# ==============================================================================
# 1. SIMULATING A "DIRTY" RAW DATASET (Incoming File)
# ==============================================================================
def generate_dirty_data():
    """Generates an intentionally messy dataset mimicking real-world data issues."""
    np.random.seed(24)
    
    data = {
        'Order_ID': [1001, 1002, 1003, 1003, 1004, 1005, 1006, 1007, 1008, 1009, 1010, 1010], # Duplicates
        'Date': ['2026-01-01', '2026-01-02', '2026/01/03', '2026/01/03', '04-01-2026', '2026-01-05', None, '2026-01-07', '2026-01-08', '2026-01-09', '2026-01-10', '2026-01-10'], # Missing/Inconsistent Dates
        'Product_Category': ['Electronics', '  furniture', 'Electronics', 'Electronics', 'Clothing', 'CLOTHING', 'Office Supplies', 'Electronics', 'Furniture', None, 'Office Supplies', 'Office Supplies'], # Case issues & whitespaces & Missing
        'Revenue_Gross': ['$1,200.00', '$450.50', '$150.00', '$150.00', '$85.00', 'Missing', '$320.00', '$1,100.00', None, '$950.00', '$45.00', '$45.00'], # Special symbols, strings mixed in, Nulls
        'Units_Sold': [3, 1, 5, 5, 2, 1, np.nan, 4, 2, 6, 1, 1] # Missing numeric value
    }
    return pd.DataFrame(data)

# Load the messy source file
df_raw = generate_dirty_data()
print(" --- RAW UNCLEANED DATASET ---")
print(df_raw)
print("\n" + "="*60 + "\n")


# ==============================================================================
# 2. AUTOMATED CLEANING & TRANSFORMATION ENGINE (ETL)
# ==============================================================================
def automated_cleaning_pipeline(dirty_df):
    """Executes structural and mathematical data cleaning rules automatically."""
    cleaned_df = dirty_df.copy()
    
    # A. Deduplication
    initial_count = len(cleaned_df)
    cleaned_df = cleaned_df.drop_duplicates()
    dropped_duplicates = initial_count - len(cleaned_df)
    
    # B. Text Standardization (Casing & Trailing Whitespaces)
    if 'Product_Category' in cleaned_df.columns:
        cleaned_df['Product_Category'] = cleaned_df['Product_Category'].astype(str).str.strip().str.title()
        # Handle string representation of missing categories
        cleaned_df['Product_Category'] = cleaned_df['Product_Category'].replace('None', 'Uncategorized')
        
    # C. Coercing and Sanitizing Strings to Numeric (Fixing "$1,200" and text errors)
    if 'Revenue_Gross' in cleaned_df.columns:
        cleaned_df['Revenue_Gross'] = cleaned_df['Revenue_Gross'].astype(str)
        cleaned_df['Revenue_Gross'] = cleaned_df['Revenue_Gross'].str.replace('$', '', regex=False)
        cleaned_df['Revenue_Gross'] = cleaned_df['Revenue_Gross'].str.replace(',', '', regex=False)
        cleaned_df['Revenue_Gross'] = pd.to_numeric(cleaned_df['Revenue_Gross'], errors='coerce')
        
        # Impute missing Revenue with the median value of valid revenue rows
        revenue_median = cleaned_df['Revenue_Gross'].median()
        cleaned_df['Revenue_Gross'] = cleaned_df['Revenue_Gross'].fillna(revenue_median)

    # D. Missing Numeric Imputation
    if 'Units_Sold' in cleaned_df.columns:
        # Fill missing units with a safe default value (e.g., 1 unit) or median
        units_median = cleaned_df['Units_Sold'].median()
        cleaned_df['Units_Sold'] = cleaned_df['Units_Sold'].fillna(units_median).astype(int)

    # E. Formatting and Fixing Broken Timestamps
    if 'Date' in cleaned_df.columns:
        cleaned_df['Date'] = pd.to_datetime(cleaned_df['Date'], errors='coerce', yearfirst=True)
        # Forward fill any missing date records to keep chronological structural integrity
        cleaned_df['Date'] = cleaned_df['Date'].ffill()
        
    return cleaned_df, dropped_duplicates

# Run pipeline
df_clean, removed_dupes = automated_cleaning_pipeline(df_raw)
print(" --- AUTOMATED CLEAN DATASET RESULT ---")
print(df_clean)
print("\n" + "="*60 + "\n")


# ==============================================================================
# 3. AUTOMATED VISUALIZATION GENERATION
# ==============================================================================
# Group performance indicators for summary charts
category_summary = df_clean.groupby('Product_Category')['Revenue_Gross'].sum().reset_index()

plt.figure(figsize=(8, 4.5))
sns.set_theme(style="whitegrid")
chart = sns.barplot(data=category_summary, x='Product_Category', y='Revenue_Gross', palette='viridis')

plt.title('Automated Summary: Gross Revenue by Product Line Vertical', fontsize=12, fontweight='bold', pad=15)
plt.xlabel('Product Vertical Category', fontsize=10)
plt.ylabel('Total Sales Volume ($)', fontsize=10)
plt.tight_layout()

# Save image file to disk automatically
chart_filepath = 'summary_chart.png'
plt.savefig(chart_filepath, dpi=200)
plt.close()


# ==============================================================================
# 4. AUTOMATED REPORT BUNDLER & COMPILER (HTML Report Generation)
# ==============================================================================
report_filepath = 'Executive_Automated_Report.html'

# Calculate metrics for report summary blocks
total_rev_metrics = df_clean['Revenue_Gross'].sum()
total_units_metrics = df_clean['Units_Sold'].sum()
html_table_snippet = df_clean.to_html(index=False, classes='styled-table')

html_content = f"""
<!DOCTYPE html>
<html>
<head>
    <title>Automated Data Cleaning Summary Report</title>
    <style>
        body {{ font-family: Arial, sans-serif; margin: 30px; color: #333; background-color: #f9f9f9; }}
        .header {{ background-color: #1E3A8A; color: white; padding: 20px; text-align: center; border-radius: 6px; }}
        .kpi-container {{ display: flex; gap: 20px; margin: 20px 0; }}
        .kpi-card {{ background: white; padding: 20px; border-radius: 6px; box-shadow: 0 2px 4px rgba(0,0,0,0.1); flex: 1; text-align: center; }}
        .kpi-value {{ font-size: 24px; font-weight: bold; color: #1E3A8A; margin-top: 5px; }}
        .section {{ background: white; padding: 25px; margin-top: 20px; border-radius: 6px; box-shadow: 0 2px 4px rgba(0,0,0,0.1); }}
        .styled-table {{ width: 100%; border-collapse: collapse; margin-top: 15px; font-size: 0.9em; }}
        .styled-table th {{ background-color: #1E3A8A; color: white; text-align: left; padding: 12px; }}
        .styled-table td {{ padding: 12px; border-bottom: 1px solid #dddddd; }}
        .styled-table tr:nth-of-type(even) {{ background-color: #f3f3f3; }}
        .chart-img {{ max-width: 100%; height: auto; display: block; margin: 20px auto; border: 1px solid #ddd; border-radius: 4px; }}
    </style>
</head>
<body>

    <div class="header">
        <h1>Executive Automated Workflow Report</h1>
        <p>Data Source Sanitization & Metric Execution Intelligence Engine</p>
    </div>

    <div class="kpi-container">
        <div class="kpi-card">
            <div>Cleaned Revenue Yield</div>
            <div class="kpi-value">${total_rev_metrics:,.2f}</div>
        </div>
        <div class="kpi-card">
            <div>Units Distributed</div>
            <div class="kpi-value">{total_units_metrics:,}</div>
        </div>
        <div class="kpi-card">
            <div>Redundant Duplicate Rows Extracted</div>
            <div class="kpi-value">{removed_dupes}</div>
        </div>
    </div>

    <div class="section">
        <h2> Automated Business Graphic Deep Dive</h2>
        <img src="{chart_filepath}" class="chart-img" alt="Revenue Summary Chart">
    </div>

    <div class="section">
        <h2> Sanitized Transactional Data Grid Summary</h2>
        {html_table_snippet}
    </div>

</body>
</html>
"""

# Write HTML file to disk
with open(report_filepath, 'w') as file:
    file.write(html_content)

print(f" SUCCESS: Pipeline executed flawlessly.")
print(f" Chart file generated successfully: '{os.path.abspath(chart_filepath)}'")
print(f" Executive HTML report bundle generated successfully: '{os.path.abspath(report_filepath)}'")
