# 📩 Spam Email Detection Using Naive Bayes

## 📌 Project Overview

Spam messages are unwanted messages that may contain advertisements,
fraudulent offers, phishing attempts, malicious links, or other unwanted
content.

This project develops a machine learning-based spam detection system that
classifies text messages into two categories:

- **Ham** – legitimate messages
- **Spam** – unwanted or spam messages

The system applies Natural Language Processing (NLP) techniques for text
preprocessing, TF-IDF for feature extraction, and Multinomial Naive Bayes
for classification.

The project also evaluates the trained model on unseen test data and
demonstrates predictions on custom messages.

---

## 🎯 Objectives

- Analyze the SMS spam dataset.
- Perform exploratory data analysis.
- Preprocess text using NLTK.
- Remove unnecessary textual components such as stopwords and punctuation.
- Apply stemming.
- Extract numerical text features using TF-IDF.
- Train a Multinomial Naive Bayes classifier.
- Evaluate the model using standard classification metrics.
- Visualize model performance using a confusion matrix.
- Test the trained model on custom messages.

---

## 🔄 Project Workflow

```text
Dataset
   ↓
Data Inspection
   ↓
Exploratory Data Analysis
   ↓
Text Preprocessing
   ↓
Train / Test Split
   ↓
TF-IDF Feature Extraction
   ↓
Multinomial Naive Bayes
   ↓
Prediction
   ↓
Model Evaluation
   ↓
Custom Message Testing

## 👨‍💻 Project Information

**Project:** Spam Email Detection Using Naive Bayes

**Type:** Machine Learning Mini Project

**Program:** B.Tech Artificial Intelligence and Machine Learning

**Team:**
SREERAG N P 
SEDNA K
LOUIS KURIAN JAISON
DHANUSH SUBASH
ANAMIKA VIJAYAN
ABEL MATHEW

## 📈 Model Performance

The Multinomial Naive Bayes classifier was evaluated on a held-out test set
containing 20% of the cleaned dataset.

| Metric | Score |
|---|---:|
| Accuracy | 95.26% |
| Precision | 100.00% |
| Recall | 62.60% |
| F1-Score | 77.00% |

### Classification Report

| Class | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| Ham | 95% | 100% | 97% |
| Spam | 100% | 63% | 77% |

### Interpretation

The model achieved very high precision for spam detection, meaning that
messages predicted as spam were highly reliable. However, the spam recall
was lower, indicating that some actual spam messages were classified as ham.

This provides an opportunity for further model and preprocessing
optimization.

## 📊 Dataset Analysis

After removing 403 duplicate records, the dataset contains 5,169 
unique messages:

| Class | Number of Messages |
|---|---:|
| Ham | 4,825 |
| Spam | 747 |
| **Total** | **5,572 before deduplication** |
| **Final total** | **5,169 after deduplication** |

The dataset shows a noticeable class imbalance, with legitimate messages
being more frequent than spam messages.

## 🧪 Custom Message Testing

The trained model can also classify new user-provided messages.

Example predictions:

| Input Message | Prediction |
|---|---|
| Hey, are we meeting at 5 pm today? | HAM |
| Congratulations! You have won a free prize. Call now to claim your reward! | SPAM |
| Please send me the assignment when you get time. | HAM |

### Prediction Demo

![Custom Message Prediction](screenshots/custom_prediction.png)

## 📊 Results

The Multinomial Naive Bayes model was evaluated using an unseen test set
containing 20% of the cleaned dataset.

| Metric | Score |
|---|---:|
| Accuracy | 95.26% |
| Precision | 100.00% |
| Recall | 62.60% |
| F1-Score | 77.00% |

The model achieved perfect precision for the spam class on the test set.
However, the spam recall was 62.60%, indicating that some spam messages
were classified as ham.

This provides scope for further improvement through preprocessing and
model optimization.

### Confusion Matrix

![Confusion Matrix](outputs/confusion_matrix.png)

## 📑 Project Presentation

The complete project presentation is available below:

[📥 View / Download Project Presentation](docs/Spam_Email_Detection_Naive_Bayes_Presentation.pptx)