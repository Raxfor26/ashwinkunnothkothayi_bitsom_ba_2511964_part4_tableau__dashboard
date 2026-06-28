# Sales Dashboard Data Assumptions & Setup

## Data Connection
- **Source File:** `dashboard_sales_data.csv`
- **Format:** Comma-Separated Values (CSV)

## Field Validations & Data Types
During the data import phase into Tableau, the following validations and type conversions were applied:
- **Dates:** `order_date` and `ship_date` were validated as standard Date fields.
- **Geography:** `state` and `city` were assigned their respective geographic roles to enable map visualizations. The data represents Indian states and cities (e.g., Kerala, Bihar).
- **Measures:** `sales`, `profit`, `discount`, `quantity`, `delivery_days`, and `customer_rating` are treated as continuous numerical measures. 
- **Categorical:** `return_flag` was converted from a numerical measure to a discrete dimension, as `1` and `0` represent qualitative states (Returned vs. Not Returned) rather than mathematical values.

## Business Assumptions
- **Currency:** Sales and profit figures are assumed to be in the local currency (INR) based on the geographic focus.
- **Discount:** The `discount` field is stored as a decimal (e.g., 0.2 represents a 20% discount).
- **Delivery Timeline:** `delivery_days` is an absolute difference in days between `order_date` and `ship_date` and does not account for business vs. weekend days.

## Screenshots
![Main Dashboard](screenshots/full_dashboard.png)
![Main Dashboard](screenshots/filter_interaction_view.png)
![Main Dashboard](screenshots/category_profitability_view.png)
![Main Dashboard](screenshots/regional_performance_view.png)
![Main Dashboard](screenshots/sales_trend_view.png)