# 🚢 Titanic Dataset - Exploratory Data Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green?style=for-the-badge&logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-purple?style=for-the-badge)
![Status](https://img.shields.io/badge/Project-Completed-success?style=for-the-badge)

---

# 📌 Project Overview

The **Titanic Dataset** is one of the most famous datasets in Data Science and Machine Learning.

This project performs a detailed **Exploratory Data Analysis (EDA)** on the Titanic training dataset to uncover patterns, trends, and factors that influenced passenger survival.

The goal is to answer questions such as:

- Who had higher chances of survival?
- Did gender affect survival?
- Did passenger class impact survival?
- What role did age and fare play?
- Which features are most important for prediction?

---

# 📂 Dataset Information

Dataset Source:
- Kaggle Titanic Competition

Files Used:
- `train.csv`

Features:

| Feature | Description |
|----------|------------|
| PassengerId | Unique passenger ID |
| Survived | Survival status (0 = No, 1 = Yes) |
| Pclass | Ticket class |
| Name | Passenger name |
| Sex | Gender |
| Age | Age of passenger |
| SibSp | Number of siblings/spouses aboard |
| Parch | Number of parents/children aboard |
| Ticket | Ticket number |
| Fare | Ticket fare |
| Cabin | Cabin number |
| Embarked | Port of embarkation |

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

# 🔍 Data Cleaning Performed

### Missing Values Handling

| Column | Missing Values |
|----------|-------------|
| Age | Filled using median |
| Cabin | Large number of missing values |
| Embarked | Filled with mode |

### Duplicate Check

- Verified dataset contains no duplicate rows.

### Data Type Verification

- Checked all column datatypes.
- Converted categorical variables where required.

---

# 📊 Exploratory Data Analysis

## 1️⃣ Survival Distribution

Key Observation:

- Around **38% passengers survived**
- Around **62% passengers did not survive**

---

## 2️⃣ Gender vs Survival

### Findings

✅ Females had significantly higher survival rates.

| Gender | Survival Trend |
|----------|--------------|
| Female | High Survival |
| Male | Low Survival |

---

## 3️⃣ Passenger Class vs Survival

### Findings

- First Class passengers had the highest survival rate.
- Third Class passengers suffered the most casualties.

Survival Rate:

1. First Class → Highest
2. Second Class → Moderate
3. Third Class → Lowest

---

## 4️⃣ Age Analysis

### Findings

- Majority passengers were between 20–40 years old.
- Children had relatively better survival chances.

Visualizations:
- Histogram
- KDE Plot
- Box Plot

---

## 5️⃣ Fare Analysis

### Findings

- Higher fare passengers generally had higher survival rates.
- Indicates socioeconomic status influenced rescue priority.

---

## 6️⃣ Embarkation Port Analysis

Ports:

- S = Southampton
- C = Cherbourg
- Q = Queenstown

### Findings

Passengers embarking from Cherbourg showed higher survival percentages.

---

## 7️⃣ Correlation Analysis

Correlation Heatmap generated to identify relationships between numerical features.

Important correlations observed:

- Pclass negatively correlated with survival.
- Fare positively correlated with survival.

---

# 📈 Visualizations Included

✔ Count Plots

✔ Histograms

✔ Box Plots

✔ KDE Plots

✔ Survival Comparisons

✔ Correlation Heatmap

✔ Pairplots

---

# 🔥 Key Insights

### Most Important Survival Factors

🥇 Gender

🥈 Passenger Class

🥉 Fare

🏅 Age

---

### Survival Patterns

- Women survived more frequently than men.
- First-class passengers had better survival chances.
- Passengers paying higher fares survived more often.
- Children were prioritized during evacuation.

---

# 📁 Project Structure

```
Titanic-EDA/
│
├── train.csv
├── Titanic_EDA.ipynb
├── README.md
│
├── images/
│   ├── survival_distribution.png
│   ├── gender_survival.png
│   ├── class_survival.png
│   ├── age_distribution.png
│   └── heatmap.png
│
└── requirements.txt
```

---

# ▶️ How to Run

### Clone Repository

```bash
git clone https://github.com/yourusername/Titanic-EDA.git
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Notebook

```bash
jupyter notebook
```

---

# 📋 Requirements

```txt
pandas
numpy
matplotlib
seaborn
jupyter
```

---

# 🎯 Future Improvements

- Feature Engineering
- Outlier Treatment
- Machine Learning Models
- Hyperparameter Tuning
- Model Deployment

---

# 📊 Final Conclusion

The EDA reveals that **Gender, Passenger Class, and Fare** were the strongest indicators of survival on the Titanic.

Female passengers and those traveling in higher classes had a significantly greater chance of surviving, highlighting social and economic influences during the disaster.

---

## ⭐ If you found this project useful, consider giving it a star!

```
⭐ Star the repository
🍴 Fork the project
📢 Share with others
```

---

### Author

**Sagar Vishwakarma**
AI & ML Engineering Student 🚀
