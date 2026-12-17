# ECON3916_PS6

Quarterly Business Review: Analytics Section

1. What will revenue be next quarter, and how confident are we?
We expect revenue to be around 701,000 in Q1 2026, with a 95% prediction interval of 640,000 to 762,000. This means actual revenue could fall anywhere within that range. The forecast uses a seasonal model trained on data going back to 2015, including the years before the March 2020 disruption. This model performed slightly better than one using only post-2020 data, but the difference was not statistically significant.

One limitation is that the prediction interval accounts for normal changes in revenue, but not another major disruption like the pandemic.

What could change our answer: A recession or another major change in demand could make this forecast unreliable.
2. Are our customers one market or different groups?
Our customers fall into three main groups:
- Bargain Shoppers: Use the most discounts and make the most returns.
- High-Value Loyal Shoppers: Spend the most.
- Occasional Shoppers: Shop the least.
The groups are fairly distinct, with a silhouette score of 0.48. They also stayed mostly consistent when we reran the analysis with different samples of customers. This suggests these are meaningful customer groups rather than random patterns.

What could change our answer: If these groups do not show up again in next year's data or respond differently to marketing, we may need to rethink whether they are actually separate markets.

3. What are customers complaining about?
Shipping and delivery is the biggest source of complaints, making up 30% of support tickets. Other common complaints involve returns and refunds, product quality, payment and billing, and website and account issues. Words like "package," "tracking," and "delayed" were most commonly associated with shipping complaints.

However, the automatic ticket sorting was not very accurate, so these categories should be treated as general patterns rather than exact counts.

What could change our answer: Looking at more support tickets or using a better sorting method that understands phrases and context could change how complaints are categorized.
