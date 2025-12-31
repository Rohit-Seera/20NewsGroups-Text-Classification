# 📰 20 Newsgroups Text Classification (NLP Project)

This project performs text classification on the popular **20 Newsgroups
dataset** using classical Machine Learning models.\
The goal of this project is to compare multiple algorithms and
understand how different vectorization techniques affect performance in
multi-class text classification.

------------------------------------------------------------------------

## 📂 Dataset

Dataset Used: **20 Newsgroups Dataset**

-   20 different topic categories\
-   Thousands of news-like documents\
-   Real-world forum / discussion style data

Dataset Source:\
Loaded from Kaggle dataset directory:\
`/kaggle/input/20newsgroupdataset/20news`

------------------------------------------------------------------------

## 🧹 Text Preprocessing

Custom text preprocessing pipeline:

-   Lowercasing\
-   Removing HTML Tags\
-   Removing Emails\
-   Removing URLs\
-   Removing Special Characters & Numbers\
-   Stopwords Removal (NLTK)\
-   Tokenization\
-   Stemming using Porter Stemmer

------------------------------------------------------------------------

## 🔠 Vectorization

Two different vectorization approaches were used in this project:

### ✅ 1️⃣ TF-IDF Vectorization

Used only with **SVM**

------------------------------------------------------------------------

### ✅ 2️⃣ Bag of Words (CountVectorizer)

Used with **RandomForest** and **Multinomial Naive Bayes**

  Parameter      Value
  -------------- --------
  ngram_range    (1,1)
  max_features   50,000

------------------------------------------------------------------------

## 🤖 Machine Learning Models & Results

  Model                          Vectorizer     Accuracy
  ------------------------------ -------------- ----------------------
  Multinomial Naive Bayes        Bag of Words   0.7796
  **SVM (Linear SVC)**           TF-IDF         **0.9026**
  **Random Forest Classifier**   Bag of Words   **0.9436 🔥 (Best)**

### 🏆 Best Model

**Random Forest + Bag of Words (Unigram, 50K Features)**\
📌 Final Accuracy: **94.36%**

------------------------------------------------------------------------

## 🧪 Custom Text Prediction

Notebook also supports user text prediction.

Example: \`\`\` Input: "NASA and ISRO are space exploration agencies"
Output: sci.space \`\`\`

------------------------------------------------------------------------

## ⚙️ How to Run

### Install Dependencies

\`\`\` pip install -r requirements.txt \`\`\`

### Run Notebook

\`\`\` practice-20newsgroup.ipynb \`\`\`

------------------------------------------------------------------------

## 📦 Requirements

See requirements.txt

Basic dependencies include: - pandas\
- numpy\
- scikit-learn\
- nltk

------------------------------------------------------------------------

## ✨ Future Improvements

-   Hyperparameter tuning\
-   Experiment with Bigrams / Trigrams\
-   Visualization (Confusion Matrix)\
-   Deep Learning models (LSTM / BERT)\
-   Save trained model for deployment

------------------------------------------------------------------------

## 👤 Author

**Rohit Meena**
