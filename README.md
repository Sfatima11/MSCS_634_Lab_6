# MSCS 634 – Lab 6: Association Rule Mining with Apriori and FP-Growth

**Student:** Saba Fatima

## Purpose
This lab applies association rule mining to the UCI Online Retail transactional dataset. It cleans item-level invoice data, explores product frequency and co-occurrence, mines frequent itemsets with Apriori and FP-Growth, generates association rules, and compares algorithm efficiency.

## Key Insights
- Frequent product combinations can reveal meaningful market-basket patterns.
- Rules with strong confidence and lift greater than 1 indicate positive product associations.
- With the same minimum support, Apriori and FP-Growth should identify the same frequent itemsets.
- FP-Growth is generally faster because it avoids Apriori's repeated candidate generation.
- Strong rules can support cross-selling, bundles, recommendations, and merchandising.

## Challenges and Decisions
- Cancelled invoices, missing descriptions, nonpositive quantities, and invalid prices were removed.
- UK transactions were used to keep Apriori computation manageable.
- Minimum support was set to 0.02.
- Minimum confidence was set to 0.50.
- Support, confidence, and lift were interpreted together.

## Files
- `MSCS_634_Lab_6.ipynb`
- `README.md`

## Requirements
```bash
pip install pandas numpy matplotlib seaborn mlxtend openpyxl
```

Run the notebook from top to bottom. It will use a local `Online Retail.xlsx` if available; otherwise it attempts to load the public UCI dataset.
