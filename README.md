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

I split orders by what is known about them. Accounting net revenue cannot be calculated, as refunds, discounts, credits and tax details are not in the data. The actual amount on delivered-status lines is reported as a status-based value only, not as net revenue. Shipped orders without a delivery update are shown separately, and the recorded amount trends use both. Cancelled, pending, returned, rejected, lost and damaged orders are left out. Pending orders are also left out of cancellation rates, as their final result is not known yet. Amounts filled with the median are kept separate and are not counted anywhere. Return rates use only order lines with a final outcome. An item or order line means one row of the data.

### Financial Performance
* The actual amount of all order items, including cancelled, pending and returned ones, is ₹7.86 crore. ₹1.87 crore of it is the actual amount of orders with a delivered status.
* Another ₹5.10 crore is in shipped statuses without a delivery confirmation, almost all of it Amazon orders. Together they are ₹6.96 crore, which is not all completed sales.
* 7,791 items had no amount, and filling them with the median adds ₹47.1 lakh. Only 218 of these items (₹1.32 lakh) are shipped or delivered, and they are not counted.
* Cancelled orders had an actual value of ₹69.3 lakh, returned ₹12.7 lakh, still returning ₹1.08 lakh, rejected ₹7,295 and pending ₹6.2 lakh.
* If all shipped and pending lines were completed, the amount would be ₹7.03 crore. This is a what-if, not revenue.
* In June, 20.8% of the combined amount has a delivered status, compared with 29.1% in April and 29.5% in May. The rest is in shipped statuses without a delivery update. Overall, 26.8% has a delivered status, which shows how much got a delivery update, not how many parcels reached buyers.
* Every order item and every rupee is counted once: the status groups add up to all 1,28,943 items and ₹7.86 crore of actual amounts.
* Average order value uses only orders where every line is delivered or shipped and has an actual amount (1,00,097 orders). It is ₹694.94 for these orders and ₹702.09 for delivered orders only. 2,262 orders have an actual amount of ₹0, and without them it is ₹711.01.
* April had the highest sales at ₹2.57 crore, then ₹2.35 crore in May and ₹2.04 crore in June. June has only 29 days of data, so I also checked sales per day. It fell 11.5% in May and 6.9% in June.
* The number of orders fell, but AOV rose from ₹672 in April to ₹708 in June, so the drop comes from fewer orders and not lower spending.
* In the weekly chart, the first and last points are low because those weeks are incomplete.
* Sunday has the highest sales per day (₹8.27 lakh) and Thursday the lowest (₹7.15 lakh).
* 74% of the amount comes from orders with a promotion ID on all lines, and these orders spend more (₹732 vs ₹605 with no promotion ID recorded). Each order is counted in one group only. Almost all Merchant orders have one, so this is partly a fulfilment difference, and it shows a link, not that promotions cause higher spending.
* For delivered orders only, the median order value is ₹659, JNE3797 is still the top style and the top 20% of styles bring 74% of delivered sales.
* Set and Kurta are the top categories. Style JNE3797 has the highest recorded amount.
* From April to June, Set sales fell 30.6% and Kurta 17.9%, but Western Dress grew 26.8%. Per day, as June has one day less, Set fell 28.3%, Kurta 15.1% and Western Dress grew 31.2%.
* Set and Kurta sell almost the same units, but Set earns ₹832 per unit and Kurta ₹455.

### Customer Insights
* Maharashtra and Karnataka lead in both sales and units sold, and Bengaluru is the top city.
* Among the top 10 states, buyers in Haryana (₹733) and Uttar Pradesh (₹725) spend the most per order, and Tamil Nadu (₹656) the least.
* 14.33% of order lines were cancelled (127,996 lines, pending left out). Set (14.70%) and Kurta (14.65%) had the highest cancellation rates. By state, Kerala (17.9%), Andhra Pradesh (16.6%) and Odisha (16.3%) were the highest.
* Among the 1,19,498 orders with no pending line, 14.39% have at least one cancelled line, and 17,194 of these 17,196 orders are fully cancelled. In Kerala, Andhra Pradesh, Odisha and Bihar, Merchant cancels more than Amazon. This is a link, not proof that Merchant causes it.
* Merchant orders are cancelled more than Amazon orders in every main category (Dupatta has only 3 lines and is not compared).
* Among big cities, Hyderabad has the highest cancellation rate (14.4%) and Bengaluru the lowest (11.7%).
* Cancelled Set lines had an actual amount of ₹34.7 lakh, half of the amount on cancelled lines.
* XS (16.8%) and S (15.3%) have the highest line cancellation rates, and larger sizes lower.
* B2C makes up almost all orders. B2B has only 718 shipped or delivered orders compared to 99,589 for B2C, but B2B buyers spend more per order (₹766 vs ₹694) and cancel less (8.4% vs 14.4%, both by line and by order). Both buy almost the same mix of categories, and B2B buys slightly more units per order (1.11 vs 1.08).
* There is no customer ID, so I checked repeat orders by postal code instead. 63.4% of the postal codes that ordered in April ordered again in May and 60.3% in June. This shows repeat demand from areas, not from the same customers.

### Logistics
* Amazon fulfils about 70% of order lines. AOV is similar for Amazon (₹692) and Merchant (₹703).
* Actual amounts are only seen for Amazon.in. The 124 Non-Amazon lines have no amount, so their sales are unknown, not zero.
* 210 shipped lines have courier status Cancelled or Unshipped, but they are worth only ₹432, so they do not change the results.
* Merchant orders are cancelled more than Amazon orders (17.7% vs 12.9%), and this is true in every month.
* Merchant share of sales was about 29% in April and May, and fell to 24% in June.
* Standard shipping looks worse than Expedited (17.4% vs 13.0% cancelled), but this is because all Merchant orders use Standard. Comparing Standard orders only, Merchant still cancels more (17.7% vs 4.5%), although Amazon has only 1,073 Standard lines, so this is a link, not a cause.
* Almost only Merchant orders get a delivery update. Only 11 of 89,673 Amazon lines are marked delivered. For the shipped ones, the data does not show whether they were delivered or failed.
* 947 order lines (854 orders) are pending, including 8 marked Shipping. 887 of them have an order age of 0 to 2 days as of 29 June 2022, and 58 of the 60 older ones are Amazon orders. This is days since the order, not time spent in pending.

### Product and Inventory
* Set (41,807 units) and Kurta (41,696) have the highest quantity on delivered and shipped lines.
* Most orders have only 1 item (about 1.08 units per order on average). 112 shipped and delivered lines have Qty 0 (₹7,245) and are flagged for checking.
* M, L and XL have the highest quantity. Set is highest in M, while Kurta is highest in L.
* The top 20% of styles bring 75.7% of shipped and delivered sales (74.0% of delivered sales), and 289 styles sold 5 or fewer units in three months. There is no stock data, so this shows demand, not stockouts or overstock.

### Returns
* Return rates use only the 30,741 order lines with a final outcome (delivered, returned, rejected, lost or damaged). Almost all are Merchant orders.
* The return rate is 6.35%. Rejected orders are kept separate, and the rejection rate is only 0.04% (11 lines). Weighted by Qty, the unit return rate is 6.38%. 145 lines are still on the way back and are not counted yet.
* Set (6.71%) and Kurta (6.40%) have the highest return rates among the main categories.
* Counted by order and category pairs, using only orders where every line has a final outcome (28,959 pairs from 28,433 orders), the return rate is 6.47% (Set 6.75%, Kurta 6.61%). The wider check with 28,961 pairs gives the same rates. Saree, Bottom and Blouse have too few pairs for a reliable rate.
* XS (7.68%) and S (7.16%) have higher return rates than L and XL (5.99%).
* Bihar (10.9%), West Bengal (8.8%) and Uttar Pradesh (8.4%) have the highest return rates among states with at least 500 such lines.
* By style, SET110 (11.5%), SET288 (10.5%) and SET345 (10.1%) have the highest return rates among styles with at least 100 lines. JNE3797 has the most returns only because it sells the most, and its rate (5.4%) is below average.
* By order month, the return rate fell from 6.9% for April orders to 5.3% for June orders, but June orders had less time to be returned. The data has the order date, not the return date.
* B2B buyers return less than B2C (3.5% vs 6.4%), but B2B has only 258 lines (9 returns), so this is descriptive only.
* 18,338 lines were cancelled and 1,953 returned. The two rates use different bases, so they are not compared directly.

## Recommendations

1. **Find out why Set is falling.** It is the biggest category and caused most of the drop from April to June. Check stock and pricing first.
2. **Check stock for Western Dress.** It was the only large category that grew.
3. **Review Merchant cancellations,** starting with Kerala and Andhra Pradesh, where about 1 in 5 Merchant items is cancelled.
4. **Check the size chart for XS and S,** and start recording return reasons to confirm if fit is the problem.
5. **Review the 289 slow styles** before ordering more stock. Some may be new, so check launch dates first.
6. **Fix delivery updates for Amazon orders.** Without them, most of the sales value can't be confirmed.
7. **Market to the top areas first,** like Maharashtra, Karnataka and Bengaluru. B2B orders are larger, so bulk offers can be tested, but the group is small.
8. **Improve service policies.** Offer easy size exchanges, and ask for a reason at every cancellation and return.
9. **Record customer ID, delivery date, stock, product cost and refunds,** so repeat customers, shipping time, stockouts and profit can be measured.

## Limitations

* There is no customer ID, so true customer retention could not be measured. The postal code check is only a rough idea.
* There is no delivery date, so shipping time could not be calculated.
* Amazon orders have almost no delivery or return updates, so most of their sales cannot be confirmed and their return rate is not known.
* 7,791 items have no actual amount, and 7,560 of them are cancelled orders. Their real value is not known, so they are shown only as estimates.
* Almost all cancelled orders have no promotion ID, so promotions are compared only for shipped and delivered orders.
* There is no stock data, so stock planning is based on units sold only.
* Some city names still contain postal codes or spelling mistakes. This does not change the top cities.
* The data covers only about three months, so the trends are for this period and are not seasonal patterns.
* Accounting net revenue cannot be calculated, as refunds, discounts, credits and tax details are not in the data. The delivered-status actual amount is a status-based value only.
* Profit cannot be calculated, as there is no product cost or fulfilment cost data.
* There are no ratings, reviews or complaints, so customer satisfaction cannot be measured directly.
* Qty is not always 1, so rates are counted per order line, with a Qty-weighted return rate shown as well.
* The 6 duplicate rows are assumed to be accidental copies. 33 postal codes are still missing.

## Challenges I Faced

The date column had two different formats, and the same state was written in different ways, so both needed cleaning.

The main challenge was deciding which orders to count, because the data has 13 different order statuses. I reported the actual amount on delivered-status lines as a status-based value, not as net revenue, showed shipped orders separately and kept pending, returned and rejected orders in their own groups. Another challenge was making clear whether each rate counts order lines, orders or order and category pairs.

## Conclusion

The business depends heavily on Set and Kurta, and the slowdown from April to June came mainly from fewer orders, with Set falling the most. Western Dress was the one large category that grew.

Cancellations are a bigger problem than returns in number: 18,338 items were cancelled and 1,953 were returned. Merchant orders and small sizes stand out for cancellations.

The main limitation is that ₹5.10 crore of shipped orders have no delivery update, so the final sales figure is not known. With only three months of data, I also can't say if the June drop is seasonal.

## How to Run

Open the notebook in Google Colab and click Runtime, then Run all. The dataset downloads automatically from Google Drive, so there is no need to upload anything.

## Author

Manisha Mali

LinkedIn: [www.linkedin.com/in/manisha-mali-970b44129](https://www.linkedin.com/in/manisha-mali-970b44129)
