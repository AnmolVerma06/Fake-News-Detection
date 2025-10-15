# 📰 Fake News Detection System

## 📖 Overview
**Fake News Detection System** is an end-to-end **Text Mining and Machine Learning** project designed to classify and identify misleading or false news articles.  
It walks through all critical stages of a typical data science pipeline — from preprocessing raw text data to applying machine learning algorithms for classification.

This project aims to automatically detect whether a news article is **real** or **fake**, leveraging **Natural Language Processing (NLP)** and **Supervised Learning** techniques.

---

## 🚀 Features
- Comprehensive **data preprocessing**, cleaning, and transformation.  
- Exploration and visualization of textual data for deeper understanding.  
- Comparison of multiple machine learning models:  
  - Logistic Regression  
  - Naive Bayes  
  - Support Vector Machine (SVM)  
  - Random Forest  
- Model performance evaluation using **Accuracy**, **Precision**, **Recall**, and **F1 Score**.  
- **Hyperparameter tuning** for optimal model performance.  
- Modular codebase — easy to extend and integrate with new datasets.  

---

## 🧩 Project Structure
The repository is divided into the following main components:

1. **Data Preprocessing & Cleaning**  
   - Removing punctuation, stopwords, and special characters.  
   - Tokenization, stemming/lemmatization, and text normalization.  

2. **Exploratory Data Analysis (EDA)**  
   - Statistical summaries and distribution plots.  
   - Word clouds and frequency-based insights for fake vs real news.  

3. **Model Implementation & Evaluation**  
   - Applying various classification algorithms.  
   - Comparing models based on performance metrics.  

4. **Model Optimization**  
   - Fine-tuning hyperparameters of the best-performing algorithm.  
   - Improving generalization and reducing overfitting.  

---

## 🧠 Algorithms Used
| Algorithm | Description |
|------------|--------------|
| **Logistic Regression** | A baseline linear model for text classification. |
| **Naive Bayes** | Fast and effective for bag-of-words representation. |
| **Support Vector Machine (SVM)** | Captures non-linear boundaries for complex data. |
| **Random Forest** | Ensemble learning model for robust performance. |

---

## 📊 Dataset
The project uses two datasets:
- `True.csv` — contains legitimate news articles.  
- `Fake.csv` — contains false or misleading news articles.  

📁 Both datasets can be found in the repository under:  
`/Fake-News-Detection/data/`

Each dataset contains:
- `title` — headline of the article  
- `text` — main content  
- `subject` — news category  
- `date` — publication date  

You can also use alternative datasets such as the [Kaggle Fake News Dataset](https://www.kaggle.com/c/fake-news/data).

---

## ⚙️ Technologies & Tools
- **Python 3.x**  
- **Pandas**, **NumPy**, **Matplotlib**, **Seaborn** — Data preprocessing and visualization  
- **scikit-learn** — Machine learning models and evaluation  
- **NLTK / spaCy** — Natural Language Processing  
- **Jupyter Notebook** — Development and experimentation  

---

## 🧪 Results
After model evaluation, performance metrics such as **Accuracy**, **Precision**, **Recall**, and **F1-Score** are compared.  
The final tuned model achieved strong results in detecting fake vs real news articles.