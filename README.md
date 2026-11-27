# 📊 Instructor Effectiveness Modeling

### Machine Learning | Python | Data Science | EdTech

An exploratory Data Science and Machine Learning project focused on analyzing instructor effectiveness in an EdTech environment.

---

## 📌 Project Overview

This project aims to evaluate instructor effectiveness by analyzing course batch performance data.

Instructors may teach multiple batches and courses. The project combines different performance indicators to calculate an Instructor Effectiveness Score, categorize instructors into performance tiers, and build a Machine Learning model to predict these tiers.

## 🎯 Objectives

- Analyze instructor and batch-level performance data.
- Perform Exploratory Data Analysis (EDA).
- Develop a weighted Instructor Effectiveness Score.
- Aggregate batch-level metrics at the instructor level.
- Categorize instructors into Low, Medium, and High effectiveness tiers.
- Train and evaluate a Random Forest classification model.
- Identify important features and understand model limitations.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab / Jupyter Notebook

## 📂 Project Structure

```text
instructor-effectiveness-modeling/
│
├── Instructor_Effectiveness_Modeling.ipynb
└── README.md
```

## 📈 Project Workflow

1. Data Loading and Understanding
2. Data Cleaning and Exploration
3. Exploratory Data Analysis
4. Feature Scaling and Engineering
5. Instructor-Level Aggregation
6. Effectiveness Score Calculation
7. Performance Tier Classification
8. Random Forest Model Training
9. Model Evaluation and Feature Importance
10. Business Insights and Limitations

## 🤖 Machine Learning Model

A Random Forest Classifier is used to predict instructor effectiveness categories:

- Low Effectiveness
- Medium Effectiveness
- High Effectiveness

Model performance is examined using classification metrics and a confusion matrix.

**Important:** The effectiveness tiers are generated using a weighted scoring approach based on the same performance indicators used by the model. Therefore, the model learns to reproduce these rule-based labels rather than independently establish actual instructor quality.

## ⚠️ Limitations

- The dataset contains batch-level information, not individual student-level records.
- Batch sizes and student enrollment counts are unavailable.
- Some performance indicators may be influenced by external factors.
- The generated effectiveness labels are proxy labels, not independently verified ground truth.
- The model should not be used as the sole basis for real-world instructor performance evaluation.

## 📁 Dataset

The notebook uses an EdTech instructor effectiveness dataset containing batch-level performance indicators.

The dataset is not included in this repository.

## 👨‍💻 Author

**Somenath Baidya**

B.Sc. Information Technology (Data Science)

GitHub: [SomenathBaidya](https://github.com/SomenathBaidya)

---

*An academic Data Science and Machine Learning project exploring instructor performance analytics in the EdTech domain.*
