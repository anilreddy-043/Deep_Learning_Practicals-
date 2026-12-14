# 🎬 Movie Review Sentiment Analysis

## 📌 Project Overview

Movie Review Sentiment Analysis is a Natural Language Processing (NLP) and Machine Learning project that analyzes movie reviews and classifies them into **Positive** or **Negative** sentiments.

The project uses text preprocessing, feature extraction, and machine learning algorithms to understand customer opinions and predict the sentiment expressed in movie reviews.

## 🎯 Project Objectives

- Analyze movie reviews using Natural Language Processing (NLP).
- Identify positive and negative customer opinions.
- Clean and preprocess textual data.
- Convert text into numerical features.
- Train machine learning models for sentiment classification.
- Evaluate model performance using classification metrics.
- Predict sentiment for new movie reviews.

## 📂 Dataset Description

**Dataset:** IMDb Movie Reviews Dataset (50K Reviews)

The dataset contains 50,000 movie reviews labeled as:

- Positive
- Negative

**Main Columns:**
- `review` – Contains movie review text.
- `sentiment` – Represents the sentiment label.

## 🛠️ Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- Scikit-learn
- Regular Expressions (Regex)
- Jupyter Notebook / Google Colab

## ⚙️ Project Workflow

1. **Data Collection**
   - Load the IMDb movie reviews dataset.

2. **Data Cleaning**
   - Handle missing values.
   - Remove HTML tags.
   - Remove unnecessary characters.
   - Clean duplicate records if required.

3. **Text Preprocessing**
   - Convert text to lowercase.
   - Remove punctuation and special characters.
   - Remove stopwords.
   - Apply stemming or lemmatization.

4. **Exploratory Data Analysis (EDA)**
   - Analyze positive and negative reviews.
   - Visualize sentiment distribution.
   - Identify frequently occurring words.
   - Generate word clouds.

5. **Feature Extraction**
   - Apply CountVectorizer.
   - Apply TF-IDF Vectorizer.

6. **Model Training**
   - Logistic Regression.
   - Multinomial Naive Bayes.
   - Support Vector Machine (SVM).

7. **Model Evaluation**
   - Accuracy Score.
   - Precision.
   - Recall.
   - F1-Score.
   - Confusion Matrix.

8. **Sentiment Prediction**
   - Predict whether a new movie review expresses positive or negative sentiment.

## 📊 Expected Results

The trained machine learning model predicts the sentiment of movie reviews.

| Input Review | Predicted Sentiment |
|---|---|
| This movie is amazing and wonderful! | Positive |
| The movie was boring and disappointing. | Negative |
| Excellent acting and fantastic story. | Positive |
| Waste of time and very poor direction. | Negative |

*Note: These are illustrative examples, not measured model results.*

## 📁 Project Structure

```text
Movie-Review-Sentiment-Analysis/
│
├── dataset/
│   └── IMDB_Dataset.csv
│
├── notebooks/
│   └── Movie_Review_Sentiment_Analysis.ipynb
│
├── models/
│   └── sentiment_model.pkl
│
├── images/
│   ├── sentiment_distribution.png
│   ├── wordcloud.png
│   └── confusion_matrix.png
│
├── requirements.txt
├── README.md
└── .gitignore
```

## 🚀 Installation & Setup

**Step 1: Clone the Repository**

```bash
git clone https://github.com/anilreddy-043/Movie-Review-Sentiment-Analysis.git
```

**Step 2: Navigate to the Project Folder**

```bash
cd Movie-Review-Sentiment-Analysis
```

**Step 3: Install Required Libraries**

```bash
pip install -r requirements.txt
```

**Step 4: Launch Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5: Run the Notebook**

Open `Movie_Review_Sentiment_Analysis.ipynb` and execute the cells step by step.

## 💡 Applications

- Movie review analysis.
- Customer feedback analysis.
- Product review classification.
- Opinion mining.
- Social media sentiment analysis.
- Brand reputation monitoring.

## 🔮 Future Enhancements

- Develop a real-time sentiment prediction application.
- Build an interactive web application using Streamlit.
- Implement advanced NLP techniques.
- Experiment with LSTM, RNN, and BERT models.
- Support multiple sentiment categories.
- Deploy the model using Flask or FastAPI.

## 👨‍💻 Author

**SEELAM ANIL REDDY**

🎓 B.Tech – Computer Science and Engineering (2026)

💻 Aspiring Data Scientist | Data Analyst | Python Developer

🔗 **GitHub:** https://github.com/anilreddy-043

🔗 **LinkedIn:** https://www.linkedin.com/in/anil-reddy-seelam/

## ⭐ Acknowledgment

This project was developed as part of my Data Science and Machine Learning learning journey to gain practical experience in Natural Language Processing and sentiment classification.

---

⭐ If you find this project useful, consider giving it a star!
