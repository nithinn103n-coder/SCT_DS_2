# Titanic Dataset – Exploratory Data Analysis (EDA)

## 📌 Project Overview
This project performs **Exploratory Data Analysis (EDA)** on the famous **Titanic dataset** using Python.  
The objective is to understand survival patterns based on factors such as **gender, passenger class, age**, and other attributes.

---

## 📂 Dataset
- **Dataset Name:** Titanic Dataset  
- **Source:** Kaggle / Public CSV file  
- **File Used:** `titanic.csv`

### Key Features
- `Survived` – Survival status (0 = No, 1 = Yes)
- `Pclass` – Passenger class
- `Sex` – Gender
- `Age` – Age of passengers
- `Fare` – Ticket fare
- `Embarked` – Port of embarkation

---

## 🛠️ Technologies Used
- **Python**
- **Pandas** – Data manipulation
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization

---

## 🔄 Data Cleaning Steps
The following preprocessing steps were applied:

1. Filled missing **Age** values using the **median**
2. Filled missing **Embarked** values using the **mode**
3. Dropped the **Cabin** column due to excessive missing values

---

## 📊 Exploratory Data Analysis
The following visual analyses were performed:

### 1. Survival Count
- Shows total number of survivors vs non-survivors

### 2. Survival by Gender
- Compares survival rates between males and females

### 3. Survival by Passenger Class
- Analyzes survival based on ticket class (Pclass)

### 4. Age Distribution
- Displays age distribution using histogram and KDE curve

### 5. Correlation Heatmap
- Shows relationships between numerical variables

---

## 📈 Key Observations
- Females had a **higher survival rate** than males
- Passengers in **1st class** had better survival chances
- Younger passengers had slightly better survival probability
- Fare and passenger class show correlation with survival

---

## ▶️ How to Run the Project
1. Install required libraries:
   ```bash
   pip install pandas matplotlib seaborn


---

## ▶️ How to Run the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/nithinn103n-coder/SCT_DS_2.git
---
    cd SCT_DS_2
---
    pip install pandas matplotlib seaborn
---
    python titanic_eda.py
---

If you want, I can also:
- Simplify this for **college submission**
- Add **screenshots section**
- Make it **ATS / internship-ready**
- Rename sections as per **SkillCraft format**

Just tell me 👍
  
