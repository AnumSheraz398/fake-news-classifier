# 📰 Fake News Classifier

An NLP and machine learning project for classifying news articles as **fake or factual** using traditional machine learning techniques.

The project explores how different text representations and linguistic features affect classification performance, comparing models such as **Logistic Regression** and **SGD Classifier**.

> **Important:** This is a machine learning classification project, not a fact-checking system. Model performance depends heavily on the dataset and labels used for training.

---

## 🎯 Project Goal

Misinformation detection is a challenging NLP problem because misleading content can use similar language and vocabulary to legitimate news.

The goal of this project was to build an end-to-end text classification pipeline and investigate how traditional NLP techniques perform on fake-news classification.

---

## 🔬 Machine Learning Pipeline

```text id="h9v4eq"
             News Article
                  │
                  ↓
          Text Preprocessing
                  │
        ┌─────────┴─────────┐
        ↓                   ↓
 Tokenization          Stopword Removal
        │                   │
        └─────────┬─────────┘
                  ↓
             Lemmatization
                  │
                  ↓
          Feature Engineering
                  │
       ┌──────────┼──────────┐
       ↓          ↓          ↓
     TF-IDF    Word2Vec    VADER
       │          │        Sentiment
       └──────────┼──────────┘
                  ↓
          Machine Learning
       ┌──────────┴──────────┐
       ↓                     ↓
Logistic Regression    SGD Classifier
       │                     │
       └──────────┬──────────┘
                  ↓
          Fake / Factual
                  │
                  ↓
             Evaluation
```

---

## 🧹 Text Preprocessing

The NLP pipeline includes:

* Tokenization
* Stopword removal
* Lemmatization
* Text cleaning

These steps transform raw article text into a representation suitable for machine learning.

---

## 🧩 Feature Engineering

The project experiments with multiple types of features:

### TF-IDF

TF-IDF represents words according to their importance within an article relative to the overall dataset.

### Word2Vec

Word embeddings are explored as an alternative representation of textual information.

### VADER Sentiment

Sentiment scores are included as an additional linguistic feature to investigate whether emotional tone contributes useful information for classification.

---

## 🤖 Models

Two traditional machine learning classifiers were explored:

### Logistic Regression

A strong baseline for text classification that works particularly well with sparse textual features such as TF-IDF.

### SGD Classifier

A computationally efficient linear classifier trained using stochastic gradient-based optimization.

---

## 📊 Evaluation

The models are evaluated using:

* Accuracy
* Precision
* Recall
* F1-score

These metrics provide a more complete view of classification performance than accuracy alone.

The current project reports approximately **90% accuracy on its test data**.

> Performance is specific to the dataset and experimental setup used in this project and should not be interpreted as 90% accuracy on arbitrary real-world news.

---

## 🧪 Experiment

The project was primarily designed as an exploration of traditional NLP and machine learning approaches.

One of the key observations was that relatively simple models such as **Logistic Regression and SGD Classifier can perform strongly when paired with appropriate text features**.

This was particularly useful for understanding that more complex models are not automatically better for every text-classification problem.

---

## 🛠️ Tech Stack

| Technology          | Purpose                                           |
| ------------------- | ------------------------------------------------- |
| Python              | ML/NLP pipeline                                   |
| Pandas              | Data processing                                   |
| Scikit-learn        | Feature extraction, model training and evaluation |
| NLTK                | Text preprocessing                                |
| VADER               | Sentiment analysis                                |
| Word2Vec            | Word embeddings                                   |
| Logistic Regression | Classification                                    |
| SGD Classifier      | Classification                                    |

---

## 📁 Project Structure

```text id="k4m2nb"
.
├── ...
├── requirements.txt
├── README.md
└── ...
```

Update this section with the actual notebook/script names and dataset structure in the repository.

---

## 🚀 Installation

### Clone the repository

```bash id="f5u2pc"
git clone https://github.com/AnumSheraz398/fake-news-classifier.git
cd fake-news-classifier
```

Run the included notebook to reproduce the experiments.

---

## 💡 Key Takeaways

This project helped me understand several important NLP concepts:

* How raw text is converted into machine-learning features
* The difference between TF-IDF and word embeddings
* How sentiment can be incorporated as an additional feature
* Why Logistic Regression is a strong baseline for text classification
* How accuracy alone can hide weaknesses in a classifier
* The importance of evaluating models using multiple metrics

Most importantly, it reinforced a practical ML principle:

> **Start with a strong, simple baseline before reaching for a more complex model.**

---

## ⚠️ Limitations

This classifier has important limitations:

* Performance depends on the training dataset.
* Dataset-specific patterns may not generalize to unseen news sources.
* A text classifier cannot independently verify whether a claim is factually true.
* Real-world misinformation detection requires broader evidence and source verification.
* The reported accuracy should not be treated as a general real-world accuracy figure.

---

## 🔮 Future Improvements

* Evaluate on a larger and more diverse dataset
* Add a held-out external test set
* Analyze class imbalance
* Add confusion matrices
* Compare additional ML and transformer models
* Perform error analysis on false positives and false negatives
* Test generalization across different news sources
* Add explainability for model predictions
* Build an interactive web interface

---

## 👩‍💻 About

Built by **Anum Sheraz** as an NLP and machine learning project exploring traditional approaches to text classification.

My broader focus is building practical AI applications using **Python, NLP, LLMs, RAG, machine learning, and modern backend technologies**.

---

## 📬 Contact

**Email:** [anum.sheraz.pk@gmail.com](mailto:anum.sheraz.pk@gmail.com)

**LinkedIn:** https://www.linkedin.com/in/anum-sheraz

**GitHub:** https://github.com/AnumSheraz398
