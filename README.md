# E Commerce Sales Analysis

This is my EDA project on Amazon India apparel sales data (31 March to 29 June 2022), done for the Jobaaj exam test. I cleaned the data, looked at sales, customers, shipping, products and returns, and wrote some suggestions at the end.

Notebook: [Open in Google Colab](https://colab.research.google.com/drive/1mADWL0uNRAuQhy9xBxRrLk4fdxeAZDeL)

## Project Requirements

The problem statement asked to:

1. Explore the dataset and understand its structure.
2. Clean the data, including replacing missing values in Amount with the median.
3. Analyse the data in five areas:
   * Financial performance (revenue growth, best sellers, seasonal trends, average order value)
   * Customer insights (top locations, cancellations, retention, B2B vs B2C)
   * Logistics (shipping, Amazon vs Merchant fulfilment, order processing)
   * Product and inventory (high demand categories, average quantity, stock planning)
   * Returns and cancellations (rates, problem categories, service policies)
4. Give recommendations and a conclusion.

## Dataset

The dataset has 1,28,949 rows and 23 columns. Each row is one product in an order. It includes order date, status, fulfilment, sales channel, shipping service level, category, size, SKU, quantity, amount, shipping city and state, promotion details and whether the order is B2B.

## Tools and Technologies

* Python
* Pandas for cleaning and analysis
* Matplotlib for charts
* Google Colab
* gdown to load the dataset from Google Drive

## Process

### 1. Data Exploration

I checked the shape, data types, missing values and duplicates. I found that Amount had 7,794 missing values, there were 6 duplicate rows, one column ("Unnamed: 22") had only False or blank values and the date was stored as text.

### 2. Data Cleaning

* Removed the "Unnamed: 22" column as it had no useful data, and the 6 exact duplicate rows. I kept repeated Order IDs because one order can have more than one product.
* Changed column names to lowercase with underscores so they are easier to use.
* Filled missing Amount with the median (605), as asked in the problem statement. I marked these values as Estimated so that they are not mixed with the actual amounts.
* Filled other missing values with "Unknown", and blank fulfilled by values with Amazon. Blank promotion IDs are marked "Not recorded", because almost all cancelled orders have none.
* Converted the date column to datetime. It had two formats, so I used the mixed format option.
* Changed postal code to a whole number.
* Fixed state names like "RJ" and "RAJSTHAN" (70 states down to 38).
* Cleaned city names and category text, and merged cities written in different ways (like Bangalore and Bengaluru).
* Added month and customer type (B2B or B2C) columns.
* Checked outliers in Amount using the IQR method on actual amounts only. 3,600 rows were above ₹1,296.50, and 96.9% of them were Set orders. These are real orders, so I kept them.

After cleaning, the data had 1,28,943 rows.

### 3. Analysis

I studied the five areas one by one using group by, percentages and charts. I wrote short observations after each part, and gave recommendations and a conclusion at the end.

## Insights

For revenue I counted only completed sales, which means orders that were shipped, delivered, picked up or out for delivery. Cancelled, pending, returned, rejected, lost and damaged orders were left out because they are not completed sales. Revenue uses only the actual amounts. The amounts filled with the median are kept separate. For cancellation rates I used all orders. Returns are recorded only for Merchant orders in this data, so I calculated return rates on Merchant orders only.

### Financial Performance
* Actual sales of all orders were ₹7.86 crore, and actual net revenue from completed sales was ₹6.96 crore (88.6%).
* 7,791 items had no amount, and filling them with the median adds ₹47.1 lakh. Only 218 of these items (₹1.32 lakh) are completed sales, and they are not included in net revenue.
* Cancelled orders had an actual value of ₹69.3 lakh, returned or rejected ₹13.8 lakh and pending ₹6.2 lakh.
* Only ₹1.87 crore (26.8%) of net revenue is confirmed as delivered to the buyer. Most of the rest is marked Shipped, because Amazon fulfilled orders have almost no delivery update in this data.
* If all pending orders are completed, net revenue can go up to ₹7.03 crore.
* Average order value is ₹695.04. 2,262 completed orders have an actual amount of ₹0, and without them it is ₹711.10.
* April had the highest revenue at ₹2.57 crore, then it went down to ₹2.35 crore in May and ₹2.04 crore in June. June has only 29 days of data, so I also checked revenue per day. It fell 11.5% in May and 6.9% in June.
* In the weekly chart, the first and last points are low because those weeks are incomplete.
* Set and Kurta are the top categories. Style JNE3797 is the best selling product.
* From April to June, Set revenue fell 30.6% and Kurta 17.9%, but Western Dress grew 26.8%.
* Set and Kurta sell almost the same units, but Set earns ₹832 per unit and Kurta ₹455.

### Customer Insights
* Maharashtra and Karnataka lead in both revenue and units sold, and Bengaluru is the top city.
* 14.22% of order items were cancelled. Set (14.59%) and Kurta (14.55%) had the highest cancellation rates. By state, Kerala (17.8%), Andhra Pradesh (16.4%) and Odisha (16.2%) were the highest.
* Merchant orders are cancelled more than Amazon orders in every category, so the fulfilment type matters more than the category.
* XS (16.7%) and S (15.2%) are cancelled the most, and larger sizes less.
* B2C makes up almost all orders. B2B has only 718 completed orders compared to 99,589 for B2C, but B2B buyers spend more per order (₹766 vs ₹695) and cancel less (8.4% vs 14.3%).
* There is no customer ID, so I checked repeat orders by postal code instead. 63.4% of the postal codes that ordered in April ordered again in May and 60.3% in June. This shows repeat demand from areas, not from the same customers.

### Logistics
* Amazon fulfils about 70% of orders.
* Merchant orders are cancelled more than Amazon orders (17.5% vs 12.8%).
* Standard shipping looks worse than Expedited (17.1% vs 12.9% cancelled), but this is because all Merchant orders use Standard.
* 939 order items are still pending, but 887 of them are only 0 to 2 days old, so they are mostly new orders. Only 52 are older than that, and 50 of those are Amazon orders.

### Product and Inventory
* Set and Kurta are in the highest demand.
* Most orders have only 1 item (about 1.08 units per order on average).
* M, L and XL are the best selling sizes. Set sells most in M, while Kurta sells most in L.
* The top 20% of styles bring 75.7% of revenue, and 289 styles sold 5 or fewer units in three months.

### Returns
* 2,109 order items were returned or rejected. All of them are Merchant orders, so the Merchant return rate is 5.37%.
* Set has the highest return rate (5.74%), then Kurta (5.28%). The main categories are close to each other.
* Among Merchant orders with a final result, 6.83% came back. Bihar (12.2%), West Bengal (9.4%) and Uttar Pradesh (9.1%) are the highest among states with at least 500 such items.
* XS (6.18%) and S (5.93%) are returned more often than L (5.04%) and XL (5.09%).
* Style JNE3797 has the most returns, but it is also the best seller.
* Cancellations are a much bigger problem than returns.

## Recommendations

1. Focus stock and marketing on Set and Kurta, and keep enough Western Dress stock.
2. Stock more M for Set and L for Kurta, and keep top styles always in stock while reducing slow selling styles.
3. Reduce Merchant cancellations, especially in Kerala, Andhra Pradesh and Odisha.
4. Target top states like Maharashtra and Karnataka.
5. Check quality and fit of Set and Kurta, as they are returned the most.
6. Add clear size charts, especially for XS and S.
7. Follow up on orders pending for more than 2 days.
8. Record the amount and a customer ID for every order.
9. Track revenue, AOV, cancellations and returns every month.

## Limitations

* There is no customer ID, so true customer retention could not be measured. The postal code check is only a rough idea.
* There is no delivery date, so shipping time could not be calculated.
* Returns and delivery updates are missing for Amazon fulfilled orders, so the real return rate and delivered revenue are not fully known.
* 7,791 items have no actual amount, and 7,560 of them are cancelled orders. Their real value is not known, so they are shown only as estimates.
* Shipped orders are treated as completed. Amazon orders almost never get a delivery update (only 11 of 89,673 are marked delivered), and 93.2% of Merchant orders with a final result were delivered.
* Blank promotion IDs may not be recorded, so promotions are not analysed.
* Some city names still contain postal codes or spelling mistakes. This does not change the top cities.
* The data covers only about three months, so full seasonal trends cannot be seen.

## Challenges I Faced

The date column had two different formats, and the same state was written in different ways, so both needed cleaning.

The main challenge was deciding which orders to count in net revenue, because the data has 13 different order statuses. I counted only completed sales and also checked how much revenue was confirmed as delivered.

## Conclusion

Most revenue comes from Set and Kurta and from B2C buyers. Sales fell from April to June, except for Western Dress. Reducing the 14% cancellation rate, mainly for Merchant orders, is the biggest opportunity.

## How to Run

Open the notebook in Google Colab and click Runtime, then Run all. The dataset downloads automatically from Google Drive, so there is no need to upload anything.

## Author

Manisha Mali

LinkedIn: [www.linkedin.com/in/manisha-mali-970b44129](https://www.linkedin.com/in/manisha-mali-970b44129)
