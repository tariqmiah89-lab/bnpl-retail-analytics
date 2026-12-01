# Consumer Credit (BNPL) & Retail Care Plan Performance Analysis

### Business Problem
Retail electronics merchants rely heavily on point-of-sale Buy Now Pay Later (BNPL) financing and extended care plans to boost conversion and gross margin. Using a 2,500-transaction dataset modelled on UK electronics retail, this project investigates which product categories and price tiers drive BNPL adoption and care plan attachment rates, and evaluates credit-tier approval dynamics.

### Tools & Technical Skills Used
* **SQL (PostgreSQL / SQLite):** Common Table Expressions (CTEs), `CASE WHEN` conditional aggregation, multi-level grouping, and window functions (`RANK()`).
* **Microsoft Excel & Power BI:** Data cleaning, KPI cards, category breakdown visuals, and interactive filtering.

### Key Findings & Business Recommendations
1. **Computing & Smartphones Lead BNPL Adoption:** Higher-ticket categories (£600+) see nearly double the BNPL usage compared to accessories, making point-of-sale finance a primary driver of average order value (AOV).
2. **Care Plan Attachment Peaks at 40%+ in High-Touch Categories:** Laptop and TV buyers show the strongest extended warranty attachment rates, outperforming the 33% store benchmark when bundled during checkout.
3. **Recommendation:** Prioritise pre-approved BNPL prompts and bundled care-plan offers at checkout for baskets over £400 in Computing and Vision/TV to maximise margin without increasing default risk.

### Core SQL Query (Category KPI & BNPL Summary)
```sql
WITH category_metrics AS (
    SELECT
        product_category,
        COUNT(transaction_id) AS total_orders,
        ROUND(AVG(order_value_gbp), 2) AS avg_order_value,
        ROUND(100.0 * SUM(CASE WHEN payment_method = 'BNPL' THEN 1 ELSE 0 END) / COUNT(*), 1) AS bnpl_share_pct,
        ROUND(100.0 * SUM(CASE WHEN care_plan_attached = 1 THEN 1 ELSE 0 END) / COUNT(*), 1) AS care_plan_rate_pct
    FROM retail_bnpl_transactions
    GROUP BY product_category
)
SELECT
    *,
    RANK() OVER (ORDER BY care_plan_rate_pct DESC) AS attachment_rank
FROM category_metrics;
```

### Files in This Repository
* `Project1_BNPL_Retail_Dataset.csv` – 2,500-row simulated UK retail & BNPL transaction dataset.
* `Tariq_Miah_Portfolio_Case_Studies.pdf` – Full visual case study report with charts and executive summary.
