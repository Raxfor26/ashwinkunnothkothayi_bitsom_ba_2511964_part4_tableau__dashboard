# Chart Selection Justification

This document provides a detailed explanation of the design choices made for each major chart in the Executive Sales & Performance Dashboard, aligning with visualization best practices.

## 1. Sales Trend (Line Chart)
*   **Question Answered:** How are our total sales changing over time, and are there seasonal patterns?
*   **Appropriate Chart Type:** A line chart is the standard and most effective visualization for showing continuous change over time, connecting data points to highlight trends and velocity.
*   **Fields Used:**
    *   *Columns/X-Axis:* Order Date (Month/Year)
    *   *Rows/Y-Axis:* SUM(Sales)
*   **Design Principle Applied:** Minimal clutter. The X-axis relies on the natural flow of time, avoiding the need for every single month to be heavily labeled.
*   **Mistake Avoided:** Avoided using a bar chart for time-series data, which can obscure the continuity and flow of trends.

## 2. Regional Performance (Symbol Map)
*   **Question Answered:** Which geographic regions (states) are driving the most sales, and are those sales profitable?
*   **Appropriate Chart Type:** A map provides instant geographic context that a standard table or bar chart cannot. Using symbols (circles) allows for encoding two variables simultaneously (size and color).
*   **Fields Used:**
    *   *Geography:* State
    *   *Size:* SUM(Sales)
    *   *Color:* Profit Margin (Calculated Field)
*   **Design Principle Applied:** Avoidance of misleading scales. The size of the circles scales proportionally to sales volume.
*   **Mistake Avoided:** Avoided a filled map (choropleth), as large states with low sales visually dominate smaller, high-sales states in filled maps. Symbol maps prevent geographic size bias.

## 3. Category Profitability (Bar Chart)
*   **Question Answered:** Which specific product categories and sub-categories are generating revenue, and which are losing money?
*   **Appropriate Chart Type:** A horizontal bar chart allows for long sub-category names to be easily read from left to right, and makes volume comparisons immediate.
*   **Fields Used:**
    *   *Rows/Y-Axis:* Category, Sub-Category
    *   *Columns/X-Axis:* SUM(Sales)
    *   *Color:* Category (to visually separate groups)
*   **Design Principle Applied:** Appropriate sorting. The bars are sorted in descending order by Sales, creating a clear hierarchy of performance.
*   **Mistake Avoided:** Avoided a pie chart, which would make it nearly impossible to accurately compare the volume differences between 15+ sub-categories.

## 4. Customer Segment Performance (Bar Chart)
*   **Question Answered:** Which customer segment is responsible for the highest total sales volume?
*   **Appropriate Chart Type:** A vertical bar chart (column chart) is ideal for comparing a small number of discrete categories (three segments).
*   **Fields Used:**
    *   *Columns/X-Axis:* Customer Segment
    *   *Rows/Y-Axis:* SUM(Sales)
    *   *Label:* SUM(Sales) (Value on top of bars)
    *   *Color:* Customer Segment
*   **Design Principle Applied:** Proper labels. Exact sales figures are placed on top of the bars to provide immediate, precise answers without requiring the user to hover or guess based on the Y-axis.
*   **Mistake Avoided:** Avoided forcing the Y-axis to start above zero. The axis starts at 0 to ensure the relative size of the bars accurately represents the data.

## 5. Discount vs. Profit (Scatter Plot)
*   **Question Answered:** How does the discount percentage applied to an order affect its resulting profit margin?
*   **Appropriate Chart Type:** A scatter plot is the absolute best choice for showing the correlation (or lack thereof) between two numerical/continuous variables.
*   **Fields Used:**
    *   *Columns/X-Axis:* Average Discount
    *   *Rows/Y-Axis:* Profit Margin
    *   *Detail:* Order ID (to create individual data points)
*   **Design Principle Applied:** Focus on business interpretation. The zero-line on the Y-axis (Profit Margin) is clearly visible, making it immediately obvious when a discount pushes profitability into the negative (below the line).
*   **Mistake Avoided:** Avoided aggregating all the data into a single average point. By keeping `Order ID` on the detail mark, the chart reveals the dense clusters of individual transactions happening at high discount tiers.
