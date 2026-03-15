## 1. Project Title-

## SmartCart Customer Segmentation using Unsupervised Machine Learning
## 2. Problem Statement-
## smartCart is a growing e-commerce platform with thousands of customers across different regions.
## The company currently uses generic marketing strategies for all customers, without identifying different purchasing patterns.

## This leads to:

## Inefficient marketing campaigns
## Poor customer targeting
## Difficulty identifying high-value customers
## Inability to detect churn-risk customers
## Low customer retention and engagement

## 3. Project Objective - 
## The objective of this project is to build an intelligent customer segmentation system using unsupervised machine learning (clustering).

## Goals:

## Analyze customer purchase behaviour
## Identify hidden patterns in customer data
## Group customers into meaningful clusters
## Enable personalized marketing strategies
## Improve customer retention and targeting

## 4. Attributes -
## The dataset contains 2240 customer records and 22 features representing customer demographics, purchasing behavior, and engagement.

## Customer Demographics

## Features describing personal information:
## ID – Unique customer identifier
## Year_Birth – Customer birth year
## Education – Education level
## Marital_Status – Marital status
## Income – Annual household income
## Kidhome – Number of children
## Teenhome – Number of teenagers
## Dt_Customer – Date of enrollment

## a - Purchase Behaviour (Spending)

## Amount spent on product categories:

## MntWines
## MntFruits
## MntMeatProducts
## MntFishProducts
## MntSweetProducts
## MntGoldProds

## b - Purchase Behaviour (Frequency)

## Customer purchasing channels:
## NumDealsPurchases
## NumWebPurchases
## NumCatalogPurchases
## NumStorePurchases
## NumWebVisitsMonth

## c - Customer Feedback

## Recency – Days since last purchase
## Complain – Complaint in last 2 years (1 = Yes, 0 = No)

## Approach - 
## 5. Data Preprocessing - 

## Several preprocessing steps were performed to clean and prepare the dataset.

## Handling Missing Values

## Missing values in Income were replaced with median values.

## Data Cleaning

## Removed irrelevant columns

## Checked dataset structure using:

## .head()
## .shape()
## .info()

## Feature Engineering

## Created new features to improve clustering

## Converted categorical variables into numerical format

## 6. Exploratory Data Analysis (EDA) - 

## EDA was performed to understand patterns in customer behaviour.

## Techniques used:

## Distribution plots
## Correlation analysis
## Spending pattern visualization
## Purchase channel analysis

## Libraries used:

## Pandas
## Matplotlib
## Seaborn

## Key insights explored:

## Income vs spending
## Purchase channel preference
## Product category popularity
## Customer engagement trends

##  7. Algorithm - 

## Clustering Algorithm 

## K-Means Clustering

## Steps:

## Feature scaling
## Determining optimal clusters using Elbow Method
## Applying K-Means clustering
## Assigning cluster labels to customers

## 8. Key Outcomes- 

## The model successfully segmented customers into distinct clusters based on behaviour, enabling:

## Identification of high-value customers
## Detection of low engagement users
## Better customer targeting
## Improved marketing personalization

## 9. Business Impact- 

## The segmentation model helps businesses:

## Design targeted marketing campaigns
## Improve customer retention
## Increase sales conversion
## Optimize marketing budget allocation

