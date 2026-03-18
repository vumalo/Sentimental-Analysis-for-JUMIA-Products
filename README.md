Sentiment Analysis of Mobile Phone Reviews (Jumia Dataset)
📌 Project Overview

This project analyzes customer reviews of mobile phones scraped from an e-commerce platform to uncover insights into customer satisfaction, product performance, and key complaint drivers.

Using Natural Language Processing (NLP) and sentiment analysis (VADER), the project evaluates how customers feel about different products and whether their star ratings align with the actual review text.

The results are visualized in Power BI to support business decision-making.

🔗 Project Link

👉 GitHub Repository: https://github.com/vumalo/Sentimental-Analysis-for-JUMIA-Products.git

🎯 Objectives

The project answers the following key business questions:

Are customers generally happy with these phones?

Which phones are most loved?

Which phones have the most complaints?

Are star ratings consistent with sentiment in reviews?

Which products have the highest customer engagement?

What are the most common complaints from customers?

🛠️ Tools & Technologies

Python

pandas

numpy

vaderSentiment

Jupyter Notebook

Power BI

CSV Data Storage

📂 Dataset Description

The dataset contains scraped customer reviews with the following fields:

product – Name of the phone

rating – Star rating (e.g., 5 out of 5)

title – Review title

review – Full customer review

date – Review date

compound – Sentiment score (VADER)

sentiment – Classified sentiment (positive, neutral, negative)

⚙️ Methodology
1️⃣ Data Collection

Scraped product reviews from Jumia

Saved raw data into structured CSV files

2️⃣ Data Cleaning & Preparation

Removed duplicates and missing values

Converted ratings to numeric format (rating_num)

Standardized text fields

3️⃣ Sentiment Analysis

Applied VADER Sentiment Analyzer

Generated:

neg, neu, pos scores

compound score

sentiment classification

4️⃣ Feature Engineering

Created:

Average sentiment per product

Total review count per product

Negative review filtering

Complaint summaries

5️⃣ Correlation Analysis

To check alignment between ratings and sentiment:

Computed correlation between:

rating_num and compound

Result:

Correlation = 0.43

➡ Indicates a moderate positive relationship
➡ Ratings generally align with sentiment, but not perfectly

⭐ Key Features (Added Enhancement)

End-to-end data analysis pipeline (Data Collection → Cleaning → NLP → Visualization)

Real-world dataset from an e-commerce platform

Sentiment analysis using industry-standard VADER model

Business-focused insights and storytelling

Interactive Power BI dashboard for decision-making

Combines data analysis + NLP + visualization in one project

📊 Power BI Dashboard

The dashboard includes:

🔹 Overview

Total Reviews

Average Sentiment Score

Sentiment Distribution

🔹 Product Performance

Most Loved Products (Highest Sentiment)

Most Complained Products (Lowest Sentiment)

🔹 Customer Behavior

Products with Highest Engagement (Review Count)

Review Volume vs Sentiment (Scatter Plot)

🔹 Deep Insights

Rating vs Sentiment Relationship

Complaint Keywords (Negative Reviews)

Sentiment Trend Over Time

🔍 Key Insights

Customers are generally satisfied, with a majority of positive sentiment.

Some products show high engagement but low sentiment, indicating widespread dissatisfaction.

Star ratings and sentiment show moderate alignment (0.43 correlation).

Many low-rated reviews contain mixed or neutral language, reducing correlation strength.

Common complaints revolve around:

Battery performance

Build quality

Sound issues

📈 Business Implications

Products with high complaints and high engagement require urgent attention.

Sentiment analysis provides deeper insight beyond star ratings.

Businesses should monitor text reviews, not just ratings.

Identifying complaint themes helps improve product design and customer experience.

📁 Project Structure
📦 sentiment-analysis-project
 ┣ 📜 jumia_sentiment_analysis.ipynb
 ┣ 📜 all_phones_2025-11_to_2026-01.csv
 ┣ 📜 all_phones_2025-11_to_2026-01_sentiment_results.csv
 ┣ 📜 all_phones_2025-11_to_2026-01_product_summary.csv
 ┣ 📊 jumia_dashboard.pbix
 ┗ 📄 README.md
🚀 How to Run the Project

Clone the repository

Install required libraries:

pip install pandas numpy vaderSentiment

Run the notebook:

jupyter notebook

Execute all cells in order

📌 Future Improvements

Use advanced NLP models (e.g., BERT)

Add aspect-based sentiment analysis (battery, screen, etc.)

Automate data pipeline using Airflow

Deploy dashboard online

👤 Author

Victor Ebere
Data Analyst | Python | Power BI | SQL

⭐ Final Note

This project demonstrates how combining data analysis + NLP + visualization can transform raw customer feedback into actionable business insights.

📢 Hashtags

#DataAnalytics #DataScience #SentimentAnalysis #Python #PowerBI #NLP #MachineLearning #DataVisualization #BusinessIntelligence #PortfolioProject #Analytics #GitHubProjects #DataAnalyst