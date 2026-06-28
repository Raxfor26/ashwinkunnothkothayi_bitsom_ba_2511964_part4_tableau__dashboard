# Calculated Fields & Business Logic

To facilitate deeper analysis and build out the dashboard, the following calculated fields were created in Tableau. These fields transform raw rows into actionable business metrics.

## 1. Profit Margin
- **Tableau Formula:** `SUM([profit]) / SUM([sales])`
- **Explanation:** Calculates the true profitability of our sales as a percentage. Using aggregate functions (`SUM`) ensures that if we drill down by Region or Category, the margin is calculated correctly for that specific grouping rather than averaging the margins of individual rows.

## 2. Cost
- **Tableau Formula:** `[sales] - [profit]`
- **Explanation:** Derives the base cost of goods sold (COGS) at the row level. This is crucial for understanding baseline expenses before markups.

## 3. Average Order Value (AOV)
- **Tableau Formula:** `SUM([sales]) / COUNTD([order_id])`
- **Explanation:** Measures the average amount spent per unique order. We use a distinct count (`COUNTD`) of the `order_id` because a single order might span multiple rows (e.g., if a customer bought both chairs and binders in one cart). 

## 4. Return Rate
- **Tableau Formula:** `SUM(INT([return_flag])) / COUNTD([order_id])`
- **Explanation:** Evaluates the percentage of unique orders that result in a return. This metric acts as a key performance indicator (KPI) for product satisfaction and operational efficiency.

## 5. Shipping Delay Bucket
- **Tableau Formula:** `IF [delivery_days] <= 2 THEN "Fast (0-2 Days)" ELSEIF [delivery_days] <= 5 THEN "Standard (3-5 Days)" ELSE "Delayed (6+ Days)" END`
- **Explanation:** Transforms the continuous `delivery_days` measure into discrete categorical bins. This allows us to easily visualize delivery performance and filter dashboards by shipping speed (e.g., investigating if "Delayed" orders have a higher "Return Rate").