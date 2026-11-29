# superstore-sales-dashboard
# Superstore Sales Dashboard

An interactive Tableau dashboard that looks at customer value, profit drivers and customer retention in the Superstore sample dataset.

🔗 **[View the live dashboard on Tableau Public](https://public.tableau.com/app/profile/debin.thapa6598/viz/Dashboard2_17959244521550/Dashboard1?publish=yes)**

[![Dashboard preview](images/dashboard.png)]

## Business Questions Answered

1. **Who are our most valuable customers?**
   "Valuable" is defined as highest total profit, with sales shown for comparison. The top customer is [name] with [$ profit]. The Top N control lets you view the top 5 to 20.

2. **What makes us the most profit?**
   Copiers (about $56K), Phones (about $45K) and Accessories (about $42K) earn the most profit. Tables loses about $17.8K despite [high/moderate] sales, and Bookcases and Supplies are also negative.

3. **Is growth coming from new or returning customers?**
   About 84% of orders come from returning customers. [One sentence on how the new vs returning split changes over time.]

## Dashboard Features

- **KPI tiles:** the selected metric, % of orders from returning customers, and the top customer
- **Metric By Month:** a line chart that switches between Sales, Profit and Orders with a parameter
- **New vs Returning Orders:** monthly orders split by customer type
- **Top N Customers:** most profitable customers, with an adjustable N
- **Profit vs Sales by Sub-Category:** side-by-side bars that show products that sell a lot but earn little
- **Filter actions:** clicking a chart filters the others

## How to Use It

1. Use the **Select Metric** dropdown to switch between Sales, Profit and Orders.
2. Use **Top N** to change how many customers are shown.
3. Click a bar in the charts to filter the rest of the dashboard. Click empty space to reset it.

## Data

- **Source:** Tableau's Sample - Superstore dataset (fictional retail data, [date range])
- **Tables used:** Orders, People and Returns
- **Joins:** Orders joined to People on Region, and to Returns on Order ID [confirm the join types you used]

## Calculated Fields and Techniques

**LOD expression: first order date per customer**
```
{FIXED [Customer Name] : MIN([Order Date])}
```

**Customer type (new vs returning order)**
```
IF [Order Date] = [First Order Date] THEN "New" ELSE "Returning" END
```

**Parameter-driven metric switch (Select Metric)**
```
CASE [Select Metric]
WHEN "Sales" THEN SUM([Sales])
WHEN "Profit" THEN SUM([Profit])
WHEN "Orders" THEN COUNTD([Order ID])
END
```

**% returning orders**
```
COUNTD(IF [Customer Type] = "Returning" THEN [Order ID] END) / COUNTD([Order ID])
```

Other techniques: a Top N parameter used in a Top filter, filter actions, and a fixed-size dashboard layout (1200 x 800).

## Key Insights

- Sales alone don't show profitability: some high-selling sub-categories lose money after discounts and costs.
- Returning customers account for most orders, so retention matters more than acquisition for this business.
- [Add one insight of your own.]

## Tools

Tableau Public, Excel/CSV (Superstore sample data), GitHub

## What I'd Improve Next

- Add a geographic view of profit by state
- Add a date range filter
- Compare profit margin by region and customer segment
- [Your own idea]

## Author

**Debin Thapa**, Computer Science student at Youngstown State University, working toward a data analytics career.
[LinkedIn link]
