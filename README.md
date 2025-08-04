# Kindle Review Sentiment Analysis

📊 **A machine learning project to classify Kindle product reviews as positive or negative.**

## 📑 Table of Contents
- [📌 Problem Statement](#problem-statement)
- [🗂️ Data](#data)
- [⚙️ Approach](#approach)
- [🛠️ Tools & Technologies](#tools--technologies)
- [📁 Project Structure](#project-structure)
- [🚀 How to Run](#how-to-run)
- [📊 Results](#results)
- [🙌 Credits](#credits)

## 📌 Problem Statement
Build a sentiment analysis system to automatically classify Kindle product reviews, helping businesses understand customer feedback at scale.

## 🗂️ Data
Dataset sourced from Amazon Product Data by Julian McAuley (UCSD).  
[View dataset](https://jmcauley.ucsd.edu/data/amazon/)

## ⚙️ Approach
In this project, we used two important columns from the dataset: **'reviewText'** (the actual customer review) and **'overall'** (the product rating). We transformed the 'overall' column into binary sentiment labels: reviews with a rating ≥ 4 were labeled as **positive (1)**, and those with rating < 4 were labeled as **negative (0)**.

The approach included:
- **Data Cleaning & Preprocessing**: removing HTML tags, punctuation, converting text to lowercase, and removing stopwords to prepare text data for modeling.

- **Feature Engineering**: extracted features such as review length, average word length, and applied text vectorization techniques like Bag of Words (BOW), TF-IDF, and Word2Vec to capture semantic meaning.

- **Model Training**: built and trained machine learning models including Naive Bayes classifier. Experimented with different feature sets to compare performance.

- **Evaluation**: assessed models using metrics like accuracy, precision, recall, and confusion matrix. Visualized results using word clouds to understand most common positive and negative words.

- **Exploratory Data Analysis (EDA)**: plotted distributions of review lengths, sentiment distribution, and word frequency to get deeper insight into data before training models.

## 🛠️ Tools & Technologies
- Python (Pandas, scikit-learn, Matplotlib, Seaborn)
- Jupyter Notebook
- Git & GitHub

## 📁 Project Structure
```plaintext
kindle-review-sentiment-analysis/
├── README.md
├── requirements.txt
├── Kindle Review Sentiment Analysis.ipynb
├── data/                # Folder containing CSV or raw data
├── About the data/      
└── models/              # Saved trained models
```

## 🚀 How to Run
1. Clone this repository and install dependencies
2. Open and run `Kindle Review Sentiment Analysis.ipynb` in Jupyter Notebook

## 📊 Results
Achieved good accuracy and useful insights into positive and negative sentiment patterns.

## 🙌 Credits
Data by Julian McAuley (UCSD).  
Project by [Mridul Jindal].
