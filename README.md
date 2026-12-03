# E Commerce Sales Analysis

This is my EDA project on Amazon India apparel sales data (March to June 2022), done for the Jobaaj exam test. I cleaned the data, looked at sales, customers, shipping, products and returns, and wrote some suggestions at the end.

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

I checked the shape, data types, missing values and duplicates. I found that Amount had 7,794 missing values, there were 6 duplicate rows, one column ("Unnamed: 22") was empty and the date was stored as text.

### 2. Data Cleaning

* Removed the empty column and the 6 exact duplicate rows. I kept repeated Order IDs because one order can have more than one product.
* Changed column names to lowercase with underscores so they are easier to use.
* Filled missing Amount with the median (605), as asked in the problem statement.
* Filled other missing values with "Unknown" or "No Promotion". Filled blank fulfilled by values with Amazon.
* Converted the date column to datetime.
* Fixed state names like "RJ" and "RAJSTHAN" (70 states down to 38).
* Cleaned city names and category text.
* Added month and customer type (B2B or B2C) columns.
* Checked outliers in Amount using the IQR method. 4,177 rows were above ₹1,239, mostly Set orders. These are real orders, so I kept them.

After cleaning, the data had 1,28,943 rows.

## Insights

For revenue I removed cancelled orders since they did not bring in any money. For cancellation and return rates I used all orders.

### Financial Performance
* Total sales were ₹8.33 crore and net revenue (without cancelled orders) was ₹7.18 crore.
* Average order value is ₹695.89.
* April had the highest revenue at ₹2.63 crore, then it went down to ₹2.40 crore in May and ₹2.14 crore in June.
* Set and Kurta are the top categories. Style JNE3797 is the best selling product.

### Customer Insights
* Maharashtra and Karnataka bring the most revenue, and Bengaluru is the top city.
* 14.22% of orders were cancelled.
* B2C makes up almost all orders. B2B has only 728 orders compared to 1,02,430 for B2C.

### Logistics
* Amazon fulfils about 70% of orders.
* Merchant orders are cancelled more than Amazon orders (17.5% vs 12.8%).
* Standard shipping orders are cancelled more than Expedited (17.1% vs 12.9%).
* 939 orders are still pending, which shows some delay in processing.

### Product and Inventory
* Set and Kurta are in the highest demand.
* Most orders have only 1 item.
* M, L and XL are the best selling sizes.

### Returns
* 2,109 orders were returned or rejected, which is a return rate of 1.64%.
* Western Dress has the highest return rate at 2.21%.
* Cancellations are a much bigger problem than returns.

## Recommendations

1. Focus stock and marketing on Set and Kurta since they bring the most revenue.
2. Work on reducing Merchant order cancellations.
3. Target top states like Maharashtra and Karnataka with offers and promotions.
4. Keep more stock of M, L and XL sizes.
5. Improve Western Dress quality and product details to cut returns.
6. Speed up Merchant order processing to reduce pending and cancelled orders.
7. Add clear size charts and an easy return policy to improve customer experience.

## Limitations

* There is no customer ID, so customer retention could not be measured.
* There is no delivery date, so shipping time could not be calculated.
* The data covers only about three months, so full seasonal trends cannot be seen.

## Challenges I Faced

The date column had two different formats, which gave errors at first. I also had to fix a lot of state names because the same state was written in different ways.

## Conclusion

Most of the revenue comes from Set and Kurta and from B2C customers. Sales were highest in April and dropped slowly after that. The biggest opportunity for improvement is the 14% cancellation rate, especially for Merchant fulfilled orders.

## How to Run

Open the notebook in Google Colab and click Runtime, then Run all. The dataset downloads automatically from Google Drive, so there is no need to upload anything.

## Author

Manisha Mali

LinkedIn: [www.linkedin.com/in/manisha-mali-970b44129](https://www.linkedin.com/in/manisha-mali-970b44129)
