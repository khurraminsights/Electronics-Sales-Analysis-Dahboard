# Electronics Retail Sales Analytics | Power BI

**Business question:** Which salespeople, customers, regions and payment categories contribute recorded revenue, and how does it vary across months?

This portfolio dashboard presents an illustrative electronics retail scenario on one interactive report page. It demonstrates business reporting, revenue segmentation and dashboard interpretation.

![Electronics sales dashboard](./Electronic%20sales.JPG)

[Alternate saved preview](https://github.com/user-attachments/assets/1d03a5ee-beb1-4043-a2db-7852f4842d46)

## Report files

- [Power BI Desktop report (.pbix)](./Electronic%20Sales%20Dashboard.pbix)
- [Dashboard screenshot (.jpg)](./Electronic%20sales.JPG)

Open the PBIX in Power BI Desktop; review the saved report before refreshing. The original source rows are not separately included and refresh may require the original data path.

## Reporting design

The saved layout aggregates orders.Revenue and segments that measure by order month, salesperson, customer, region, payment type and revenue bands. Category and shipping-city slicers support focused comparisons.

| Visual | Decision question |
| --- | --- |
| Monthly revenue | Which reported months are stronger or weaker? |
| Salesperson and customer bars | Where is revenue concentrated? |
| Regional breakdown | Which areas warrant closer comparison? |
| Payment-type donut | How is recorded revenue distributed by payment method? |
| Revenue bands | How much revenue falls in each band? |

## Preview-based observations

The saved screenshot shows December at approximately 67K revenue and February at 20K. The North region shows approximately 142K; credit cards account for 259K or about 60% of revenue in the displayed payment breakdown. These are rounded screenshot values, not independently reconciled database results. The payment share is based on revenue, not the number of payments.

The preview also displays three headline labels for products, categories and shipping states. The saved layout references Min(Product Name), Min(Category) and Min(Ship State), so verify card aggregation and filters before treating these values as distinct counts. The report layout does not establish a measured growth rate, profitability or causal promotional effect.

## Analytical next steps

- Check row grain and revenue definitions; reconcile revenue totals across breakdowns.
- Confirm one year or a like-for-like period when comparing month totals.
- Use distinct-count measures for product, category and shipping state if those KPIs are intended to measure counts.
- Compare order frequency, margin and returns separately before recommending investment or customer retention action.

No affiliation with an electronics retailer or quantified business impact is claimed.

**Khurram Naveed** · [Portfolio](https://khurraminsights.github.io/Portfolio-/) · [LinkedIn](https://www.linkedin.com/in/khurram-naveed-0083851aa/)
