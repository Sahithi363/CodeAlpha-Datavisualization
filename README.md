# 📊 Amazon Reviews Data Visualization

## 📌 Overview
This project focuses on **visualizing Amazon Reviews data** to uncover patterns, trends, and sentiment distribution among customers.  
The analysis aims to provide insights into **customer satisfaction**, **product performance**, and **review behavior** through engaging plots and charts.

---

## 🎯 Objectives
- Load and explore Amazon Reviews dataset.
- Clean and preprocess review data.
- Create visualizations to represent:
  - Rating distribution
  - Review length patterns
  - Top frequently used words
  - Sentiment analysis results
- Present insights using **Matplotlib** and **Seaborn**.

---

## 🛠️ Tech Stack
- **Language:** Python 3.x
- **Libraries:**
  - `pandas` → Data manipulation
  - `numpy` → Numerical computations
  - `matplotlib` → Visualizations
  - `seaborn` → Statistical plots
  - `wordcloud` → Word cloud generation
  - `textblob` → Sentiment analysis

---

## 📂 Dataset
- **File:** `Reviews.csv`  
- **Sample Columns:**
  - `Id`
  - `ProductId`
  - `UserId`
  - `ProfileName`
  - `HelpfulnessNumerator`
  - `HelpfulnessDenominator`
  - `Score`
  - `Time`
  - `Summary`
  - `Text`

---

## 📈 Visualization Tasks
1. **Ratings Distribution** – Bar plot showing number of reviews per rating.
2. **Review Length Analysis** – Histogram of review word counts.
3. **Most Common Words** – WordCloud for most frequently used terms.
4. **Sentiment Analysis** – Polarity vs Subjectivity scatter plots.
5. **Score vs Sentiment** – Comparison between given scores and calculated sentiment.

---

## 🖼️ Example Visualizations
| Ratings Distribution | Word Cloud |
|----------------------|------------|
| ![ratings_distribution](images/ratings_distribution.png) | ![wordcloud](images/wordcloud.png) |

---

## 📜 How to Run
1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/amazon-reviews-visualization.git
   cd amazon-reviews-visualization
