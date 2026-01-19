# 📚 Amazon Best Selling Books Analysis (2009-2019)

This project performs a comprehensive Exploratory Data Analysis (EDA) on a dataset of Amazon's best-selling books over an 11-year period. The analysis aims to uncover trends in book genres, pricing strategies, and user ratings.

## 🚀 Project Overview
The notebook walks through the standard data science workflow:
* **Data Cleaning:** Identifying and removing duplicate entries and fixing data types (e.g., converting 'Price' to float for numerical analysis).
* **Exploratory Analysis:** Examining the distribution of "Fiction" vs "Non-Fiction" books.
* **Visualization:** Using statistical plots to understand the relationship between ratings, reviews, and book prices.

## 📊 Dataset
The dataset used in this analysis contains information about the top 50 bestselling books on Amazon each year from 2009 to 2019. Key features include:
- **Name:** Title of the book.
- **Author:** The creator of the work.
- **User Rating:** Average rating given by Amazon customers.
- **Reviews:** Total number of customer reviews.
- **Price:** Sale price of the book.
- **Year:** The year it ranked as a bestseller.
- **Genre:** Category (Fiction or Non-Fiction).

## 🛠️ Tech Stack
* **Python 3.x**
* **Pandas:** Data loading and cleaning.
* **NumPy:** Mathematical operations.
* **Matplotlib & Seaborn:** Data visualization and trend plotting.

## 📈 Key Insights
* **Data Integrity:** The project specifically handles duplicate records to ensure the statistical results are not skewed by recurring bestsellers.
* **Genre Trends:** Analysis of how the popularity and pricing of Fiction vs. Non-Fiction books vary over the years.
* **Rating Consistency:** Visualization of user ratings to determine the average quality threshold for bestselling books.
