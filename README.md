# Decodelabs-Task2-Exploratory-Data-Analysis-EDA
Exploratory Data Analysis (EDA) project on a cleaned E-Commerce Sales dataset, including descriptive statistics, pivot table analysis, conditional formatting, outlier detection, key business insights, and actionable recommendations.

## Project Overview

This repository contains the second phase of the Decode Labs Data Analytics Project. After completing the data cleaning process in Task 1, the cleaned dataset was analyzed using Exploratory Data Analysis (EDA) techniques to uncover patterns, trends, anomalies, and business insights.

The objective of this task is to understand the structure of the dataset, summarize key metrics, identify outliers, and generate meaningful insights that can support business decision-making.

---

## Objectives

The following EDA activities were performed:

* Conducted basic descriptive statistics (mean, median, count, minimum, maximum, range).
* Performed advanced descriptive statistics to understand data distribution.
* Summarized data using Pivot Tables.
* Applied Conditional Formatting to highlight trends, patterns, and exceptions.
* Identified outliers using statistical methods.
* Explored customer purchasing behavior and product performance.
* Analyzed payment methods, referral sources, and order statuses.

---

## Tools Used

* Microsoft Excel
* Pivot Tables
* Conditional Formatting
* Descriptive Statistics Techniques
* Outlier Detection (IQR Method)

---

## Dataset Description

The dataset contains e-commerce transaction records with fields such as:

* Order ID
* Date
* Customer ID
* Product
* Quantity
* Unit Price
* Shipping Address
* Payment Method
* Order Status
* Tracking Number
* Items in Cart
* Coupon Code
* Referral Source
* Total Price

---

## Key Findings & Observations

### Order and Sales Performance

* Total orders recorded: **1,200**
* Average quantity ordered: **3 items per order**
* Most customers purchase between **1–5 items per transaction**.
* Total revenue generated: **1,264,762**
* Average transaction value: **1,054**

### Product Performance

* **Printer**, **Tablet**, and **Chair** are the most frequently ordered products.
* **Phone** has the lowest order count among the listed products.

### Outlier Analysis

* The highest transaction value recorded is **12,476**.
* The calculated upper outlier bound is **3,330**.
* Since the maximum transaction exceeds the upper bound, the dataset contains high-value outlier transactions that may represent bulk purchases, corporate orders, or exceptional customer spending behavior.

### Order Status Analysis

* Order statuses are relatively balanced across the dataset.
* **Cancelled Orders (250)** slightly exceed **Delivered Orders (231)**.
* This may indicate potential challenges related to order fulfillment, customer satisfaction, inventory management, or delivery processes.

### Payment Method Analysis

* **Online Payment** is the most preferred payment method.
* **Gift Card** is the least utilized payment option.

### Referral Source Analysis

* **Instagram** and **Email Marketing** generate the highest customer traffic.
* **Referral Marketing** contributes the lowest number of customer acquisitions.

### Category Distribution

* Sales are fairly distributed across categories.
* No single category overwhelmingly dominates sales activity, suggesting a diversified customer demand pattern.

---

## Business Insights

1. Strong customer engagement is reflected in the steady volume of 1,200 orders.
2. High-value outlier transactions indicate opportunities to identify premium customers and bulk purchasing behavior.
3. The higher number of cancelled orders compared to delivered orders may require investigation to improve operational efficiency.
4. Digital payment channels are driving the majority of transactions, highlighting customer preference for convenience.
5. Instagram and Email campaigns appear to be the most effective marketing channels and should continue receiving strategic investment.
6. Product demand is spread across multiple categories, reducing dependence on a single product line.

---

## Recommendations

### Sales & Marketing

* Increase investment in Instagram and Email marketing campaigns due to their strong customer acquisition performance.
* Develop loyalty programs targeting high-value customers identified through outlier transactions.

### Operations

* Investigate the causes of cancelled orders and implement corrective measures to improve order completion rates.
* Monitor inventory levels for high-demand products such as Printers, Tablets, and Chairs.

### Customer Experience

* Enhance delivery tracking and communication processes to reduce cancellations.
* Promote underutilized payment methods through discounts or incentives.

### Business Strategy

* Leverage product demand insights for inventory planning and forecasting.
* Continuously monitor transaction outliers to identify potential business opportunities and fraud risks.

---

## Conclusion

The Exploratory Data Analysis provided valuable insights into customer purchasing patterns, product demand, revenue performance, payment preferences, and marketing effectiveness. The findings highlight opportunities for improving operational efficiency, strengthening marketing strategies, and maximizing revenue growth through data-driven decision-making.
