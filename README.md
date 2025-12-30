# 🌟 Autism Spectrum Disorder Prediction Using Machine Learning 🌟

## Project Overview

| Detail | Value |
| :--- | :--- |
| **Project Title** | Autism Spectrum Disorder Prediction Using Machine Learning |
| **Student** | Suyash Kumar |
| **Enrollment No.** | O24MCA160186 |
| **Program** | Master of Computer Applications (MCA) |
| **University** | Chandigarh University |
| **Project Code** | 23ONMCR-753 |

---

## 📝 Abstract

Autism Spectrum Disorder (ASD) is a neurodevelopmental condition characterized by challenges in social interaction, communication, and repetitive behaviors. Early detection of autism can play a crucial role in ensuring timely intervention and support for individuals. This project explores the use of machine learning algorithms to predict the likelihood of autism based on behavioral screening questions and demographic information.

A publicly available dataset derived from the **Autism Spectrum Quotient** (AQ-10) questionnaire is utilized for model training and evaluation. The dataset includes both quantitative and categorical features such as age, gender, ethnicity, jaundice history, country of residence, and parental relation. A robust preprocessing pipeline is designed using `ColumnTransformer` and `Pipelines` in scikit-learn, incorporating appropriate encoding techniques for each categorical feature.

To address class imbalance within the dataset, the **Synthetic Minority Oversampling Technique (SMOTE)** is integrated into the preprocessing workflow using the `imblearn` pipeline. Multiple classification models, including Decision Tree and XGBoost, are trained and evaluated to compare predictive performance. Model metrics such as accuracy and F1-score are used to assess model effectiveness.

The proposed approach demonstrates that a well-structured preprocessing pipeline, combined with resampling and ensemble learning, can significantly enhance prediction accuracy for autism detection. The study emphasizes the importance of feature encoding, balanced data handling, and algorithm selection in improving diagnostic prediction reliability.

---

## ✨ Key Findings

1.  **Preprocessing and Encoding:** Applying strategies like **OneHotEncoder** and **OrdinalEncoder** via `ColumnTransformer` significantly improved feature representation.
2.  **SMOTE Integration:** Handling class imbalance using **SMOTE** resulted in a marked improvement in recall and F1-score, making the model more effective in identifying autistic cases.
3.  **Model Comparison:** The **Decision Tree** model achieved the best predictive performance with the highest accuracy.
4.  **Pipeline Efficiency:** A unified pipeline (preprocessing, balancing, modeling) enhanced maintainability and simplified hyperparameter optimization using **RandomizedSearchCV**.
5.  **Correlation Analysis:** Behavioral features (AQ-based questions) showed stronger associations with ASD likelihood than demographic factors.

---

## 🛠️ Technologies & Libraries

The following Python libraries were essential to the project implementation:

| Library | Purpose / Functionality |
| :--- | :--- |
| **pandas** | Data manipulation and analysis |
| **numpy** | Numerical computations and array processing |
| **scikit-learn** | ML algorithms, preprocessing, and model evaluation |
| **xgboost** | Gradient boosting classifier implementation |
| **imbalanced-learn** | SMOTE and other resampling techniques |
| **matplotlib, seaborn** | Data visualization and plotting |

---

## ⚙️ Development Environment Setup

To run the project code, please follow these steps to set up your environment:

1.  **Install Python:**
    *   Ensure you have **Python 3.10 or above** installed.
    *   Download from [Python Official Website](https://www.python.org).

2.  **Set up a Virtual Environment:**
    *   Create the virtual environment:
        ```bash
        python -m venv .venv
        ```
    *   Activate the environment:
        *   **For Linux/Mac:**
            ```bash
            source .venv/bin/activate
            ```
        *   **For Windows:**
            ```bash
            .venv\Scripts\activate
            ```

3.  **Install Dependencies:**
    *   Install all required libraries using `pip`:
        ```bash
        pip install pandas numpy matplotlib seaborn scikit-learn xgboost imbalanced-learn
        ```

4.  **Start Jupyter Notebook:**
    *   Launch the development environment:
        ```bash
        jupyter notebook
        ```
    *   Load the project's Jupyter Notebook, import the AQ-10 dataset, and begin the preprocessing pipeline.
