# Insurance-Premium-Analytics-Report-Power-BI-
A Power BI solution transforming fragmented insurance data into actionable insights. Features RLS, hierarchical drill-throughs, and underwriting risk analysis.
##  Project Overview : :desktop_computer:
This project addresses data fragmentation within the insurance sector by consolidating disparate data streams from agents, regions, and policy types into a unified, actionable intelligence tool. The dashboard provides a "single source of truth" for monitoring premium performance, sales productivity, and underwriting risk.
### 1.Key Features & Technical Implementation :bar_chart:
#### Dynamic Sales Hierarchy: 
Implemented a multi-level drill-through (Zonal Manager → Regional Manager → Sales Agent → Policyholder) using Bookmark-driven navigation to create an intuitive, app-like user experience.
#### Granular Security (RLS):
Configured Row-Level Security to ensure role-based data access. The model dynamically filters data so stakeholders only interact with records relevant to their specific jurisdiction or book of business.
#### Tenure & Trend Analysis:
Developed policy band segmentation (5–20 years) to track lifecycle performance across quarters and fiscal years.
Risk Assessment Visuals: Created an Underwriting Decision Support module featuring a Line and Clustered Column chart to compare Annual Premium vs. Protection Value, surfacing high-risk exposure instantly.
#### 2. Business Metrics (KPIs) :white_check_mark:
##### Revenue Tracking:
Total Annual Premium & Premium Payable vs. Paid.
##### Operational Efficiency:
Underwriting Expenses & Total Policy count.
##### Investment Value: 
Annualized ROI & Maturity Amount projections.
###### Risk Metrics:
Protection Value vs. Premium ratios.
#### 3. Data Transformation :zap:
###### Source:
Fragmented raw dataset from csv/text
###### Data Cleaning: 
Used Power Query to handle "messy" source data, including removing duplicates, correcting data types, and fixing inconsistent regional naming.
###### Data Shaping:
Merged and appended fragmented tables (Agents, Regions, Policies) to create a clean, unified dataset.
###### Custom Columns:
Added conditional columns to create the Tenure Bands (5, 10, 15, 20 years) and date hierarchies.
###### Star Schema:
Organized data into a structured model with clear Fact and Dimension tables for better performance.

:rocket: Ultimately, this dashboard transforms a fragmented, high-risk data environment into a secure, unified command centre that empowers leaders to mitigate risk and drive premium growth through data-driven decisions.

