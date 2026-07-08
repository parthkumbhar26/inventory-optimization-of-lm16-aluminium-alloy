# Inventory Optimization of LM16 Aluminium Alloy

Inventory planning study for LM16 aluminium alloy, a primary raw material in an aluminium foundry. Built on three months of consumption and supplier lead time data to calculate Economic Order Quantity (EOQ), Safety Stock, and Reorder Level (ROL), and to compare them against the plant's existing ordering practice.

## Problem

The foundry was ordering LM16 in fixed batches of 25 tons, based on production schedule and operational judgment rather than any formal inventory model. Over the three-month study period, two furnace stoppages tied to LM16 unavailability caused roughly 8–10 hours of downtime. Supplier lead time ranged from 1 to 3 days, and daily consumption records didn't exist, which made it hard to know what inventory level was actually needed to cover normal demand and lead time variation.

## Objectives

- Analyze LM16 consumption pattern and supplier lead time
- Calculate EOQ, Safety Stock, and Reorder Level
- Compare the recommended order quantity against the existing 25-ton practice
- Estimate the operational and financial impact of the recommended policy

## Data

Three months of operational records (December–February):

| Month | Monthly Consumption (Ton) | Working Days | Avg. Daily Demand (Ton/day) |
|---|---|---|---|
| December | 110 | 26 | 4.23 |
| January | 120 | 27 | 4.44 |
| February | 95 | 24 | 3.96 |

Average daily demand across the period: **4.22 Ton/day** (325 tons over 77 working days).

Daily consumption records weren't available, so maximum daily demand was estimated using a ±20% variation on the highest month's average daily demand rather than derived statistically. This is flagged as an assumption, not a measured value.

```
Max Daily Demand = Avg Daily Demand (highest month) × (1 + Demand Variation)
                  = 4.44 × (1 + 0.20)
                  = 5.32 Ton
```

Lead time was tracked across 14 purchase orders spanning the three months, ranging from 1 to 3 days, averaging **2.14 days**.

## Method

**Safety Stock** was calculated using the Maximum-Average method, chosen for being simple to apply with the data on hand and appropriate for a medium-scale inventory system:

```
Safety Stock = (Max Demand × Max Lead Time) − (Avg Demand × Avg Lead Time)
             = (5.32 × 3) − (4.22 × 2.14)
             = 6.92 Ton → rounded to 7 Ton
```

**Reorder Level:**

```
ROL = (Avg Daily Demand × Avg Lead Time) + Safety Stock
    = (4.22 × 2.14) + 7
    = 16.03 Ton → rounded to 16 Ton
```

**EOQ**, using a material cost of ₹160/kg, ordering cost of ₹4,000/order, and holding cost at 20% of material value (₹32,000/ton/year):

```
EOQ = √(2 × Annual Demand × Ordering Cost / Holding Cost)
    = √(2 × 1266 × 4000 / 32000)
    = 17.79 Ton → rounded to 18 Ton
```

## Results

| Parameter | Existing | Optimized |
|---|---|---|
| Order Quantity | 25 Ton | 18 Ton |
| Orders per Year | 51 | 71 |
| Avg. Inventory | 12.5 Ton | 9 Ton |
| Annual Ordering Cost | ₹204,000 | ₹284,000 |
| Annual Holding Cost | ₹400,000 | ₹288,000 |
| Total Annual Inventory Cost | ₹604,000 | ₹572,000 |

Switching to the EOQ of 18 tons increases ordering frequency but cuts holding cost enough to bring total inventory cost down by **₹32,000/year**. Average inventory drops from 12.5 to 9 tons, which frees up roughly **₹5.6 lakh** in working capital that was otherwise sitting in stock.

A sensitivity table across holding cost scenarios (15%, 20%, 25%) is included in the full report to show how EOQ and savings shift if the holding cost assumption changes.

## Limitations

- Based on three months of data, which may not reflect seasonal demand or longer-term supply patterns
- Maximum/minimum daily demand is an assumed ±20% variation, not measured from actual daily records
- The financial cost of the two furnace stoppages wasn't quantified; only the downtime hours were recorded
- No sensitivity check was run on lead time variation outside the observed 1–3 day range

## Conclusion

The existing 25-ton order quantity wasn't backed by any inventory model. Recalculating it against EOQ, Safety Stock, and Reorder Level using actual consumption and lead time data drops average inventory from 12.5 to 9 tons, saves an estimated ₹32,000 a year in inventory cost, and releases about ₹5.6 lakh in working capital. The Safety Stock and Reorder Level values also give the plant a defined trigger point for reordering, which should reduce the kind of LM16 shortages that caused the furnace stoppages observed during the study.

---

**Tools used:** Excel (data analysis, EOQ/Safety Stock/ROL calculations, sensitivity table)
