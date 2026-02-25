# Truck Fleet Evaluation: Keep, Sell, or Inspect
Fleet analytics project to evaluate whether trucks should be kept, sold, or inspected
##  Project Overview
This project evaluates a fleet of trucks to determine whether each vehicle should be **kept**, **sold**, or **flagged for inspection** based on financial performance, maintenance history, utilization, and resale value.

The analysis integrates multiple operational datasets and produces a single, auto-updating master table that supports data-driven fleet decisions.

##  Business Problem
Fleet vehicles generate both value and cost. Poorly performing trucks can quietly drain resources through:
- High maintenance costs
- Low utilization
- Negative equity

The goal of this project is to answer:
- Are we still getting value from this truck?
- Will future costs outweigh its benefits?
- Should we keep, sell, or inspect this asset?

##  Data Sources
The analysis combines six datasets:

1. **Truck Finance**
   - Monthly payment
   - Remaining loan balance
   - Ownership type

2. **Maintenance PO**
   - Repair costs
   - Repair frequency
   - Maintenance cost per mile (CPM)

3. **Vehicle Distance Traveled**
   - Daily mileage
   - 10-week utilization trends

4. **Truck Odometer (Weekly)**
   - Odometer validation
   - Mileage consistency checks

5. **Stub Data**
   - Revenue collected per truck
   - Assignment history

6. **Truck Paper**
   - Estimated resale value

##  Tools & Technologies
- **Python** (pandas, numpy)
- **SQL (SQLite)** for data aggregation
- **Google Colab / Jupyter Notebook**
- **GitHub** for version control

##  Workflow
1. Clean raw Excel files using pandas
2. Load datasets into a SQLite database
3. Aggregate metrics to one row per truck using SQL
4. Build a master decision table
5. Apply rule-based logic to label each truck:
   - KEEP
   - SELL
   - INSPECT
6. Export results for reporting and modeling

##  Key Metrics Engineered
- Total maintenance cost
- Repair frequency
- Miles traveled (last 10 weeks)
- Maintenance cost per mile (CPM)
- Revenue per truck
- Equity (resale value – remaining balance)
- Utilization level

##  Decision Logic
**Sell**
- High maintenance cost
- Low utilization
- Positive equity

**Keep**
- Low to moderate costs
- Active usage
- Negative equity (resale below loan balance)

**Inspect**
- Borderline performance
- Underutilized without a clear explanation

##  Output
- A master table with one row per truck
- A recommendation label for each truck
- A structure that auto-updates when new data is added




