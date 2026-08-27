# Sentiment Analysis

## Project Overview

This project performs sentiment analysis on Twitter data using Natural Language Processing (NLP) and machine learning. The system classifies tweets into three sentiment categories: **Positive, Negative, and Neutral**.

## Objectives

* Analyze the distribution of sentiments in tweets.
* Clean and preprocess text data.
* Convert text into numerical features using TF-IDF.
* Train and compare multiple machine learning classifiers.
* Evaluate model performance using accuracy, precision, recall, F1-score, and confusion matrices.
* Analyze incorrectly classified tweets.

## Dataset

The project uses a Twitter sentiment dataset containing sentiment-labelled tweets.

The final dataset contains **57,297 records** across three sentiment classes:

* Negative
* Neutral
* Positive

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* WordCloud
* Jupyter Notebook

## Methodology

### 1. Data Preprocessing

The tweet text was cleaned by:

* Converting text to lowercase
* Removing unnecessary punctuation and characters
* Removing stopwords
* Creating a cleaned tweet column

### 2. Feature Extraction

**TF-IDF (Term Frequency–Inverse Document Frequency)** was used to convert the cleaned tweets into numerical feature vectors.

The final TF-IDF matrix contained:

* **57,297 samples**
* **5,000 features**

### 3. Train-Test Split

The dataset was divided into:

* Training samples: **45,837**
* Testing samples: **11,460**

### 4. Machine Learning Models

Three classifiers were trained and compared:

| Model               |   Accuracy |
| ------------------- | ---------: |
| Naive Bayes         |     72.41% |
| Logistic Regression |     75.97% |
| SVM                 | **77.99%** |

### 5. Evaluation

Each model was evaluated using:

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix

The project also includes:

* Sentiment distribution visualization
* WordClouds for each sentiment
* Error analysis of five misclassified tweets

## Results

The **Support Vector Machine (SVM)** achieved the highest accuracy of approximately **77.99%** and was therefore selected as the best-performing model among the tested classifiers.

## Applications

This sentiment analysis system can be useful for:

* Social media monitoring
* Customer feedback analysis
* Product review analysis
* Brand reputation monitoring
* Public opinion analysis

## Project Files

```text
DataAnalytics-L1-Task4-SentimentAnalysis/
│
├── sentiment_analysis.ipynb
├── sentiment_svm_model.pkl
├── tfidf_vectorizer.pkl
├── model_accuracy_comparison.png
├── model_comparison.csv
├── README.md
│
└── dataset/
    ├── twitter_training.csv
    └── twitter_validation.csv
```

## Conclusion

The project successfully demonstrates an end-to-end sentiment analysis workflow using NLP and machine learning. Among the tested models, SVM provided the best performance with **77.99% accuracy**. Further improvement could be achieved using advanced NLP techniques, contextual embeddings, or transformer-based models.
