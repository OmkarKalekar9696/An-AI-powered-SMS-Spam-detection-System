# AI SMS Spam Detection System

A simple Python machine learning project that detects whether an SMS message is **Spam** or **Genuine (Ham)**.

## What It Does
- Loads a dataset of 5,572 SMS messages.
- Converts text into numerical features using **TF-IDF**.
- Trains and compares three models: **Naive Bayes**, **Logistic Regression**, and **Linear SVM** (best performer at **98.03% accuracy**).
- Lets you type any SMS message to test real-time predictions using **majority voting** across all three models.

## Libraries Used
- `pandas` & `numpy`
- `matplotlib` & `seaborn`
- `scikit-learn`

## How to Run
1. Open the file in **Google Colab** or **Jupyter Notebook**.
2. Run all cells from top to bottom.
3. Enter your own SMS text in the interactive prompt at the end to test it.
