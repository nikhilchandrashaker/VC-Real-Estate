# Ventura County luxury real estate analytics

A dashboard and price model built on recent Redfin sales, meant to help agents price listings and talk clients through the market.

Dashboard: https://claude.ai/artifact/HjaiHuavVRgpzu7L26DRbv (private until you share it)

## What it does

- **Comp finder:** enter a listing to get up to eight similar sales, a suggested price range and a client-ready summary.
- **Where this listing sits:** price against living area for the chosen city and home type.
- **ZIP map:** median price per sq ft, median price or number of $1M+ sales.
- **Market overview:** headline figures, monthly sales, city rankings and sales furthest below the model estimate.

## Data

- Source: ten Redfin CSV downloads of Ventura County sales, sold mid-September to early December 2026.
- Comp finder and listing chart: 1,207 house, condo and townhouse sales at all prices.
- Market overview and map: 429 of those property types at $1M or more.
- Duplicates are removed. Records missing fields a feature needs are left out of it.
- ZIP shapes: OpenDataDE State-zip-code-GeoJSON.

## Method

**Comps** must be in the same city, be the same home type, be within 20% on size and within one bedroom. They are ranked by closeness in size, beds, baths and year built. The range is the middle half (25th to 75th percentile) of their price per sq ft, times the listing's size.

**Model:** linear regression on log price using living area, lot size, beds, baths, year built, attached or detached, and city. R² is 0.56 on the same sales it was fitted to, so accuracy on new listings is likely lower.

## Running the analysis

Needs Python with `pandas` and `numpy`. Put the `redfin*.csv` files in a folder, then run:

```
python ventura_analysis.py path/to/folder
```

It prints a summary and writes `ventura_luxury_sales.csv`, with a model estimate for each sale, to the current directory. It does not rebuild the dashboard.

## Limits

- This is not an appraisal or a full comparative market analysis.
- Views, beach proximity, condition and upgrades are not measured.
- About three months of data cannot show seasonality or long-term trends.
- Redfin downloads omit some MLS listings.
- Check Redfin and MLS terms before sharing the dashboard or data publicly.
