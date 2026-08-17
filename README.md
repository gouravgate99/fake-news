# Fake News Detection

## 📌 Project Overview

This project focuses on detecting whether a news article is **Fake News** or **Real News** using Natural Language Processing (NLP) and Machine Learning techniques.

The project uses news article text as input and builds classification models to predict the authenticity of the news.

---

## 🎯 Objective

The main objective is to develop a machine learning-based system that can classify a given news article into:

- **0 → Fake News**
- **1 → Real News**

---

## 📂 Dataset

The project uses two CSV files:

- `Fake.csv` – contains fake news articles
- `True.csv` – contains real news articles

The datasets contain the following columns:

- `title` – News headline
- `text` – News article content
- `subject` – News category
- `date` – Publication date

The original dataset contains:

- **23,481** fake news articles
- **21,417** real news articles

A target column named `class` is created:

```python
df_fake["class"] = 0
df_true["class"] = 1
