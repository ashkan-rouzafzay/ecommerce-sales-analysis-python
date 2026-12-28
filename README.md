# E-commerce Sales Analysis (Python)

Which products and customers really bring in the money for an online shop? This project analyses about 540,000 order lines from a UK online retailer with Python and pandas.

## Key insights

- **Sales peak in November.** November 2011 was the best month, with £1.45 million in product sales.
- **Two of the ten best sellers were not real successes.** *Paper Craft, Little Birdie* (100%) and *Medium Ceramic Top Storage Jar* (95%) were almost completely cancelled after the order. Looking only at orders gives the wrong top 10.
- **A small group of customers matters most.** The top 10% bring in 60% of the sales with a known customer.
- **35% of customers ordered only once.** That makes a second order a clear target for marketing.

![Sales per month](images/monthly_sales.png)

![Top 10 products after cancellations](images/top_products.png)

## Approach

1. Load the data and check missing values and dates
2. Clean it: remove duplicates, split off cancelled orders, and leave out postage, fees and corrections
3. Analyse sales per month and per product, before and after cancellations
4. Group customers by recency, frequency and monetary value (RFM)

## Limits

- The data stops on 9 December 2011, so that month is incomplete.
- About 25% of the rows have no customer ID. They are left out of the customer analysis only.
- Cancellations cannot be linked to the exact original order, so they are compared per product and per customer.

## Run it

1. Download the [Online Retail dataset](https://archive.ics.uci.edu/dataset/352/online+retail) from UCI and save it as CSV in `data/raw/online_retail.csv`
2. Install the packages and open the notebook:

```bash
pip install -r requirements.txt
jupyter notebook notebooks/01_data_exploration.ipynb
```

The notebook expects dates like `12/1/2010 8:26` (month first).

## Tools

Python, pandas, matplotlib, Jupyter Notebook

## Next step

Repeat the main questions in SQL.
