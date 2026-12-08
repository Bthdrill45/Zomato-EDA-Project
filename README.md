# Zomato Exploratory Data Analysis (EDA) Using Python

## Project Overview
This project focuses on Exploratory Data Analysis (EDA) of a Zomato restaurant dataset using Python. It explores restaurant categories, customer votes, ratings, online ordering, table booking availability, and approximate cost for two people to identify meaningful patterns and insights.

## Objectives
- Understand the dataset structure and summary statistics.
- Clean and prepare data for analysis.
- Identify missing values and duplicate records.
- Analyze restaurant categories based on votes, ratings, and costs.
- Explore the relationship between ratings, votes, and online ordering.

## Tools & Technologies
- **Python**
- **Jupyter Notebook**
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization

## Dataset
The dataset contains **148 restaurant records and 7 columns**.

| Column | Description |
|---|---|
| Restaurant Name | Name of the restaurant |
| Online_Order | Online ordering availability |
| Book_Table | Table booking availability |
| Rate | Restaurant rating |
| Votes | Number of customer votes |
| Approx_Cost(For Two People) | Approximate cost for two |
| Listed_In(Type) | Restaurant category |

## Data Cleaning
The following preprocessing steps were performed:
- Converted restaurant ratings from text format (e.g., 4.1/5) into numeric values.
- Standardized column names to lowercase.
- Renamed the approximate cost column to `approx_cost`.
- Checked for missing values and duplicate records.
- Verified dataset structure and data types.

**Data Quality Results:**
- Total records: 148
- Total columns: 7
- Missing values: 0
- Duplicate rows: 0

## Exploratory Data Analysis (EDA)

The project explores the following 10 questions:

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is most common in the dataset?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?

Visualizations include bar charts, pie charts, scatter plots, histograms, box plots, and heatmaps.

## Key Findings

1. **Most Common Category:** Dining represents 110 out of 148 records (74.3%).
2. **Highest Customer Votes:** Dining received the highest total votes (20,363).
3. **Table Booking:** Only 8 restaurants (5.4%) offer table booking.
4. **Most Voted Restaurant:** Empire Restaurant leads with 4,884 votes, followed by Meghana Foods with 4,401.
5. **Rating and Votes:** Ratings and votes have a moderate positive correlation (approximately 0.49).
6. **Highest Average Rating:** Other category has the highest average rating of 3.91.
7. **Overall Rating:** The average rating is 3.63, with 3.8 as the most frequent rating.
8. **Highest Average Cost:** Buffet restaurants have the highest average cost for two (671.43).
9. **Online Ordering:** Restaurants offering online ordering have a higher average rating (3.86) compared to those without it (3.49).
10. **Online Ordering Availability:** Dining has the highest number of records without online ordering (77).

## Conclusion

The analysis shows that Dining is the most common restaurant category and receives the highest total customer votes, while Buffet restaurants have the highest average cost for two people. The Other category has the highest average rating. Table booking is uncommon in the dataset, and restaurants offering online ordering show higher average ratings.

These findings provide insights into restaurant categories, customer engagement, ratings, and service availability. The results are based on the 148 supplied records and should not be generalized to all Zomato restaurants.
