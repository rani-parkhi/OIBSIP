# Google Play Store Analysis

## Internship Task
Oasis Infobyte – Data Analytics  
Level 2 – Task 4

## Objective
Perform a comprehensive analysis of the Google Play Store ecosystem by cleaning app data, exploring categories, ratings, installs, pricing, revenue, and user review sentiment.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- TextBlob / WordCloud
- Plotly
- Jupyter Notebook

## Datasets
The project uses two datasets:

- `googleplaystore.csv` – Google Play Store app information
- `googleplaystore_user_reviews.csv` – User reviews and sentiment information

## Analysis Performed

### 1. Data Cleaning
- Checked missing values and duplicates
- Removed 483 duplicate app records
- Handled missing values
- Converted Reviews, Installs, and Price into numeric formats
- Converted Last Updated into datetime format
- Corrected an invalid/malformed category record

### 2. Category Analysis
Analyzed the number of apps across categories and identified highly saturated categories.

### 3. Ratings Analysis
Studied the distribution of app ratings and calculated average ratings by category.

### 4. Size and Installs Analysis
Examined the relationship between app size and number of installs.

Correlation obtained:
**0.169**, indicating a weak positive relationship.

### 5. Pricing and Revenue Analysis
Compared free and paid applications, analyzed paid-app prices, and estimated revenue using:

`Estimated Revenue = Price × Installs`

### 6. Sentiment Analysis
Analyzed user reviews and classified them into:
- Positive
- Negative
- Neutral

Sentiment distribution:
- Positive: 23,998
- Negative: 8,271
- Neutral: 5,163

### 7. Sentiment by Category
Compared positive and negative reviews across different app categories.

### 8. Visualizations
The project includes:
- Bar charts
- Histograms
- Scatter plots
- WordClouds
- Interactive Plotly visualization

## Key Insights

- Family, Game, and Tools are among the most saturated app categories.
- Events, Education, and Art & Design have high average ratings.
- User reviews are predominantly positive.
- Family, Lifestyle, and Game show strong estimated revenue potential among paid apps.
- App size has only a weak relationship with the number of installs.

## Recommendations

1. Developers should differentiate their products in highly saturated categories.
2. User reviews and ratings should be continuously monitored to improve user experience.
3. Developers should carefully evaluate free, freemium, and paid monetization strategies based on their target market.

## Project Files

```text
DataAnalytics-L2-Task4-GooglePlayStoreAnalysis/
│
├── Google_Play_Store_Analysis.ipynb
├── README.md
└── dataset/
    ├── googleplaystore.csv
    ├── googleplaystore_user_reviews.csv
    └── googleplaystore_cleaned.csv

Conclusion

This project demonstrates an end-to-end data analytics workflow, from data cleaning and exploratory analysis to visualization and sentiment analysis, providing practical insights for mobile app developers.