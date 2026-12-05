# E-commerce Customer Behavior and Sales Analysis

Analysis of 17,049 online orders to find what drives revenue, where to focus, and who the most valuable customers are. Built with Python (pandas, matplotlib, seaborn) in a Jupyter notebook.

## Business problem
An online retailer wants to understand which products, cities, and customers generate the most revenue, and whether discounts and delivery speed influence customer satisfaction, so it can focus its marketing, stock, and retention efforts.

## Data
- **Source:** Kaggle
- **Size:** 17,049 orders from 5,000 customers across 10 cities
- **Period:** January 2023 to 25 March 2024
- **Fields:** order date, customer age and gender, city, product category, price, quantity, discount, total amount, payment method, device, session behaviour, delivery time, and customer rating
- **Quality:** no missing values after cleaning

## Questions answered
1. Which product categories drive revenue?
2. How do sales change over time?
3. Which cities matter most?
4. Do discounts or delivery time affect customer ratings?
5. Who are the most valuable customers?

## Key findings

**1. Electronics drives nearly half of revenue.**
Electronics generates about 48% of total revenue, even though each category has a similar number of orders (about 2,000 to 2,250). The reason is price: the average electronics order is about 5,054, compared with about 163 for Books.

![Revenue by category](images/01_revenue_by_category.png)

**2. Revenue is steady, with no strong seasonality.**
Monthly revenue stays between about 1.3M and 1.6M, peaking in December 2023. March 2024 looks like a drop, but the data ends on 25 March, so that month is incomplete and is shown with a dashed line.

![Monthly revenue](images/02_monthly_revenue.png)

**3. Three cities produce about half of revenue.**
Istanbul alone contributes about 26%, and Istanbul, Ankara, and Izmir together contribute about 52%.

![Revenue by city](images/03_revenue_by_city.png)

**4. Discounts and delivery time have almost no effect on ratings.**
Discounted and full-price orders both average about 3.9 stars. Discounted orders have a lower average value (about 1,178 vs 1,338). The correlation between delivery days and rating is close to zero (about -0.01).

![Ratings, discounts and delivery](images/04_rating_discount_delivery.png)

**5. A small group of customers generates most of the revenue.**
The top 20% of customers generate about 59% of revenue, and about 88% of orders come from returning customers.

![Customer value](images/05_customer_value_pareto.png)

## Recommendations
- **Protect electronics:** keep stock, pricing, and promotions focused on the category that carries half of revenue.
- **Review discount strategy:** discounts did not improve ratings and went with lower order values, so test whether they are needed.
- **Invest in the top cities:** prioritise marketing and delivery in Istanbul, Ankara, and Izmir, and investigate why smaller cities lag.
- **Build a loyalty programme:** target the top 20% of customers to protect the majority of revenue.
- **Look beyond delivery speed for satisfaction:** it showed no clear link to ratings in this data, so other factors (product quality, service) should be explored.

## Limitations
- The data is from a public dataset, so findings illustrate method rather than real business performance.
- Ratings may be influenced by factors not in the data.
- The final month is partial, so it is not used to judge a trend.

## Tools
Python, pandas, matplotlib, seaborn, Jupyter Notebook, VS Code, Git and GitHub

## Files
- `analysis.ipynb`: full analysis with code and charts
- `images/`: exported charts used in this README
- `Cleaned Dataset 01.xlsx`: dataset used

## Author
**Ntwenhle Qwabe**: Business Analyst | BI and Data Analytics
