# E-commerce Customer Segmentation and Sales Analysis

A practice project using Python (Pandas), SQL and Power BI planning.

**Data:** synthetic (made-up) demo data, not real customers.

## Questions
- Which customer groups bring the most revenue?
- How many customers buy more than once?
- Which product categories earn the most?

## What I did
- Checked that customer and order IDs are unique, and that quantities and prices are valid
- Kept only delivered orders for sales figures
- Grouped customers with RFM (recency, frequency, monetary value) in Python
- Wrote SQL queries for revenue, repeat customers, cities and payment types

## Results (delivered orders)
| Measure | Value |
|---|---|
| Delivered orders | 1,167 |
| Customers | 335 |
| Revenue | 858,314 |
| Customers who bought more than once | 87% |
| Average review score (all reviews) | 3.92 out of 5 |

- **High Value** customers (82 of 335) gave **41%** of revenue.
- **At Risk** customers (104) gave **16%** of revenue.
- Books, Home and Sports were the top categories, each about 15% of revenue. The differences are small.

## Suggestions
- Keep High Value customers with loyalty offers.
- Send win-back offers to At Risk customers and measure the response.

## Limitations
The data is synthetic, so these results do not describe real customer behaviour.

## How to run
```
pip install -r requirements.txt
python python/run_analysis.py
```
Results are saved in `outputs/`.

## Next step
Build the Power BI dashboard using `powerbi/Dashboard_Build_Guide.md` and add screenshots.
