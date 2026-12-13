# Pakistan Real Estate: Prices and Rental Yield

An analysis of Zameen.com property listings from five Pakistani cities. It shows where properties are expensive, where rent is high compared with the price, and what is linked to asking prices.

## What is this project about?

Property prices in Pakistan are very different from one city and one neighborhood to another. That makes it hard for an investor to compare places. In this project we look at property listings from Karachi, Lahore, Islamabad, Rawalpindi and Faisalabad (August 2018 to August 2019) and try to answer three questions:

1. How do asking prices and rents differ across cities and locations?
2. Where is the gross rental yield highest?
3. How do property size and other features relate to asking prices?

**Rental yield** means yearly rent divided by the purchase price, as a percentage. It tells you how much rent a property earns each year for every Rs 100 paid to buy it.

## The data

- Source: Zameen.com listings, from the [Kaggle dataset](https://www.kaggle.com/datasets/huzzefakhan/zameencom-property-data-pakistan).
- Raw data: 191,393 listings and 17 columns
- After cleaning: 191,012 listings (126,885 for sale and 64,127 for rent)
- All prices are **asking prices** from the website, not final deal prices

## What we did

1. **Cleaned the data in 15 steps.** The area was stored as text (like 6 Kanal), so we converted it into numbers (marla and kanal). About 25% of agency and agent values were empty. 13% of bedroom values and 25% of bath values were 0, which really means not listed. We also found impossible values, like a house with 403 baths.
2. **Removed only 381 listings (0.2%).** This includes 81 listings with fake prices (like Rs 1) that we noticed while checking our own rankings.
3. **Created new columns:** price per marla (so small and big properties can be compared fairly), plot size group, price band and month.
4. **Explored the data:** listings by city, property types, prices, rents, plot sizes, bedrooms and agency listings.
5. **Calculated rental yield** for every location and property type that has at least 30 sale and 30 rent listings (153 places).
6. **Used MultiIndex, pivot tables and a simple regression** to look deeper.

## Main findings

**Prices and rents by city**
- Lahore is the most expensive city to buy in (about Rs 2.15 million per marla) and Rawalpindi is the cheapest (Rs 1.70 million).
- Karachi has the highest rent (Rs 6,667 per marla per month).
- So the city that is most expensive to buy in is not the most expensive to rent in.
- A typical sale listing is Rs 13.5 million for 6.5 marla. A typical rental is Rs 45,000 per month.

**Houses and flats**
- In every city, a marla of house costs more than a marla of flat. Flats are 17% to 43% cheaper per marla.

**Rental yield**
- The typical gross yield is **3.80%** (range: 1.69% to 8.36%).
- **Flats give the best yield** (4.77%, against 3.73% for houses). All 10 best places are flats, and 9 of the 10 worst are houses.
- City medians are close (Karachi 3.60% to Lahore 4.11%), so **the location and the property type matter more than the city**.

**What is linked to price**
- Plot size has the strongest link with price (correlation 0.85). Bedrooms (0.67) and baths (0.64) come next.
- In a simple regression on 81,927 houses, **each extra marla adds about Rs 1.85 million** to the asking price, and size explains about 64% of the differences in house prices.
- Agency listings ask for 10% to 21.6% more per marla than private listings, in every city.

**Over time**
- The median sale price per marla rose **9.1%** from August 2018 to July 2019 (Rs 1.83 million to Rs 2.00 million). Rent rose 8.1%.

## How we checked our work

- Our area conversion matched an independent calculation for all 191,012 listings.
- There are no duplicate rows or property IDs.
- We flagged 20,907 unusual listings (outliers) but kept them. When we removed them as a test, the typical sale price only moved from Rs 2.00 million to Rs 1.93 million.
- About 24% of listings looked like repeats (same details, different ID). Removing them changed the typical yield from 3.80% to 3.81%.
- We tried a minimum of 10, 20, 30 and 50 listings per place, and the typical yield stayed between 3.75% and 3.84%.
- We used **medians** instead of averages, because prices are very skewed.

## Limits

- These are asking prices, not final selling prices.
- The data covers about one year.
- Yield is **gross**. It does not include maintenance, taxes, empty months or loan costs.
- The number of listings grows over time because the site keeps listings online, so we use prices, not counts, for the trend.
- The regression and the correlations show relationships, not causes.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## Files in this repository

| File | What it is |
|---|---|
| `Real_Estate_Analysis.ipynb` | The full analysis, from cleaning to findings |
| `DataSci_project.pdf` | The presentation slides|

## Data credit

The data comes from Zameen.com listings shared on Kaggle by huzzefakhan.
