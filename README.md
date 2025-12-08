# 📘 Student Mental Health -- Data Analysis & Depression Prediction

This project analyzes a **Student Mental Health Survey dataset** and
builds a **machine-learning model to predict depression levels** based
on demographic, lifestyle, and academic factors.\
The notebook includes data cleaning, preprocessing, exploratory analysis
of categorical attributes, and a CatBoost-based prediction model.

## 📂 Project Structure

    📁 Student-Mental-Health
    │── 📄 Student mental health .ipynb     # Main analysis & ML notebook
    │── 📄 students_mental_health_survey.csv  # Dataset (if included)
    │── 📄 README.md                        # Project documentation

## 🎯 Objectives

The notebook performs the following tasks:

-   Load and inspect the Student Mental Health dataset\
-   Handle duplicates and missing values\
-   Explore categorical features and their relationship with\
    **stress level**, **anxiety score**, and **depression score**\
-   Preprocess data:
    -   Manually map ordinal categories\
    -   One-hot encode nominal categorical columns\
-   Train and evaluate a **CatBoost** model for depression prediction

## 📊 Exploratory Data Analysis (EDA)

The notebook performs:

-   `df.head()`, `df.info()`, `df.describe()`\
-   Visual exploration of categorical variables\
-   Summary of missing values\
-   Removal of duplicates (`drop_duplicates`)\
-   Dropping rows with missing data (`dropna`)\
-   Automated EDA using **ydata_profiling.ProfileReport**

EDA focuses primarily on categorical columns and how they correlate with
mental-health indicators such as:

-   **Stress level**\
-   **Anxiety score**\
-   **Depression score**

## 🧹 Data Preprocessing

### ✔ Manual Mapping

Some ordinal categorical features are manually converted into ordered
numeric values.

### ✔ One-Hot Encoding

All non-ordinal categorical columns are transformed using one-hot
encoding.

## 🤖 Machine Learning: Depression Prediction

### **CatBoostClassifier**

-   Handles categorical data efficiently\
-   Reduces preprocessing overhead\
-   Provides fast and accurate gradient boosting

Workflow: - Train-test split\
- Model training\
- Prediction\
- Performance evaluation

## 🧰 Technologies Used

-   Python 3.x
-   Pandas
-   NumPy
-   Matplotlib / Seaborn
-   ydata-profiling
-   Scikit-learn
-   CatBoost
-   Jupyter Notebook

## ▶️ How to Run the Notebook

1.  Clone the repository:

    ``` bash
    git clone https://github.com/your-username/Student-Mental-Health.git
    ```

2.  Install required packages:

    ``` bash
    pip install -r requirements.txt
    ```

3.  Open the notebook:

    ``` bash
    jupyter notebook
    ```

4.  Run:\
    **Student mental health .ipynb**

## 📈 Key Insights

-   Many features are categorical\
-   Stress, anxiety, and depression analyzed via category distributions\
-   Encoding is crucial for ML performance\
-   CatBoost performs well with categorical data

## 🚀 Future Improvements

-   Add hyperparameter tuning\
-   Compare additional ML models\
-   Visualize performance metrics\
-   Build a Streamlit dashboard

## 🤝 Contributing

Open to issues and pull requests.

## 📜 License

Licensed under the MIT License.
