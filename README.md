# 🚗 Road Accident Severity Prediction

**End-to-end Data Analytics & Machine Learning pipeline: Python Data Cleaning → SQLite Database → SQL & Python EDA → Visualizations → ML Severity Classification**

![Python](https://shields.io)
![SQLite](https://shields.io)
![Pandas](https://shields.io)
![Scikit-Learn](https://shields.io)
![Jupyter](https://shields.io)

**12,316 accident records · 32 features · 3 Severity Classes (`Slight`, `Serious`, `Fatal`) · 84.7% Best Model Accuracy · Serialized ML Pipeline (`.pkl`)**

📓 [Main ML & Analytics Notebook](Road_Accident_Severity_Prediction.ipynb) • 📊 [EDA & Model Charts](graphs/)

---

## 📌 Table of Contents
* [Business & Safety Problem](#-business--safety-problem)
* [Key Results at a Glance](#-key-results-at-a-glance)
* [Project Pipeline & Architecture](#-project-pipeline--architecture)
* [Project Walkthrough](#-project-walkthrough)
* [Visualizations & Model Evaluation](#-visualizations--model-evaluation)
* [Key Insights](#-key-insights)
* [Real-World Use Case & Recommendations](#-real-world-use-case--recommendations)
* [Tech Stack & Skills Demonstrated](#-tech-stack--skills-demonstrated)
* [Repository Structure](#-repository-structure)
* [How to Run](#-how-to-run)
* [About the Author](#-about-the-author)

---

## 🎯 Business & Safety Problem

Road traffic accidents cause severe human and economic losses, yet raw incident logs often contain missing records and unstructured fields that limit proactive road safety planning. Traffic authorities and safety analysts need an automated, data-driven workflow to uncover high-risk patterns and predict incident severity rapidly.

**This project answers three core questions:**
1. **📊 Risk Pattern Discovery:** How do weather conditions, road surfaces, lighting, vehicle types, and casualty counts influence accident severity?
2. **🗄️ Structured Reporting:** How can raw accident CSV data be cleaned and stored in a relational database for repeatable SQL analytics?
3. **🤖 Predictive Classification:** Can a trained Machine Learning model accurately classify new accidents into **Slight Injury**, **Serious Injury**, or **Fatal injury**?

---

## 📈 Key Results at a Glance

| Metric / Finding | Value | Why It Matters |
| :--- | :--- | :--- |
| **📁 Dataset Volume** | **12,316 records · 32 features** | Comprehensive multi-factor historical road accident dataset |
| **⚖️ Class Distribution** | **85.36% Slight · 13.57% Serious · 1.07% Fatal** | Highlights severe real-world class imbalance in traffic incidents |
| **🏆 Best Model (Decision Tree)** | **84.70% Accuracy** (`max_depth=5`) | Outperforms Random Forest on overall accuracy and saved for production inference |
| **🌲 Random Forest (`class_weight='balanced'`)** | **68.22% Accuracy** (`35%` Fatal recall) | Trades overall accuracy for higher sensitivity on rare `Fatal` and `Serious` cases |
| **💾 Production Artifact** | **`road_accident_model.pkl`** | Bundles model, feature encoders, and target encoder via Joblib for instant inference |

---

## 🏗️ Project Pipeline & Architecture

```text
Raw CSV Dataset (12,316 × 32) ──▶ Mode Imputation & Cleaning ──▶ SQLite DB (road_accident.db)
                                                                        │
        ┌───────────────────────────────────────────────────────────────┴───────────────────────────────────────────────────────────────┐
        ▼                                                                                                                               ▼
SQL Aggregations & Pandas EDA ──▶ Charts (graphs/*.png)                                        Scikit-Learn Training (Decision Tree vs Random Forest)
                                                                                                                                        │
                                                                                                                                        ▼
                                                                                                   Saved Model Package (road_accident_model.pkl) ──▶ Live Inference
```

---

## 🔍 Project Walkthrough

### 🐍 Step 1: Data Ingestion, Cleaning & SQLite Storage
`Road_Accident_Severity_Prediction.ipynb` → `road_accident.db`
* Loaded **12,316 rows and 32 columns** from CSV using **Pandas** and audited missing values across fields such as `Defect_of_vehicle` (4,427 nulls), `Service_year_of_vehicle` (3,928 nulls), and `Work_of_casuality` (3,198 nulls).
* Applied **mode imputation** across columns with missing values and verified zero duplicate records (`df.duplicated().sum() == 0`).
* Exported the cleaned dataset into a relational **SQLite** table (`accidents` inside `road_accident.db`) for structured SQL querying.

### 📊 Step 2: SQL & Python Exploratory Data Analysis (EDA)
`Road_Accident_Severity_Prediction.ipynb` → `graphs/`
* Executed **SQL `GROUP BY` queries** on SQLite to extract total accident counts and breakdowns across severity levels, weather conditions, vehicle types, and road surface conditions.
* Computed exact severity percentages in Python: **Slight Injury (85.36%)**, **Serious Injury (13.57%)**, and **Fatal injury (1.07%)**.
* Generated and exported distribution charts to the `graphs/` folder using **Matplotlib** and **Seaborn**.

### 🤖 Step 3: Machine Learning Classification & Inference Pipeline
`Road_Accident_Severity_Prediction.ipynb` → `road_accident_model.pkl`
* Selected key environmental and incident features (`Weather_conditions`, `Road_surface_conditions`, `Light_conditions`, `Type_of_vehicle`, `Speed_Limit`, `Number_of_vehicles_involved`, `Number_of_casualties`) and encoded categorical variables using `LabelEncoder`.
* Performed an **80/20 stratified train-test split** (`2,464` test samples) to preserve class proportions.
* Trained and compared **Decision Tree (`84.70%` accuracy)** and **class-balanced Random Forest (`68.22%` accuracy)**, plotted the confusion matrix, and serialized the winning model alongside its encoders into `road_accident_model.pkl` using **Joblib**.

---

## 📊 Visualizations & Model Evaluation

| Severity Distribution | Weather Conditions Analysis |
| :---: | :---: |
| ![Severity Distribution](graphs/severity_distribution.png) | ![Weather Analysis](graphs/weather_analysis.png) |

| Road Surface Analysis | Model Confusion Matrix |
| :---: | :---: |
| ![Road Condition Analysis](graphs/road_condition_analysis.png) | ![Confusion Matrix](graphs/best_model_confusion_matrix.png) |

---

## 🧠 Key Insights

* **Majority of Incidents Occur in Normal Conditions:** SQL and visual analysis show that most logged accidents happen under **Normal weather** and **Dry road surfaces**, indicating driver behavior and traffic volume are primary volume drivers.
* **High-Involvement Vehicle Categories:** **Automobiles** and **heavy lorries (`41–100Q`)** account for the largest share of recorded collisions across the 17 vehicle categories.
* **Accuracy vs. Minority Recall Trade-off:** Because `Slight Injury` makes up **85.36%** of cases, a standard Decision Tree achieves **84.70%** overall accuracy, whereas applying `class_weight='balanced'` in Random Forest boosts **Fatal injury recall from 0% to 35%**—a critical insight for safety-sensitive ML applications.

---

## 🚀 Real-World Use Case & Recommendations

| # | Action / Application | Expected Impact |
| :--- | :--- | :--- |
| **1** | **Severity-Aware Emergency Dispatch** | Integrates `road_accident_model.pkl` into traffic control systems to flag potential `Serious` or `Fatal` crashes for priority ambulance dispatch. |
| **2** | **Targeted Heavy-Vehicle & Corridor Enforcement** | Focuses traffic monitoring on high-frequency vehicle segments (Automobiles & heavy lorries) and high-risk junction/lane-change zones. |
| **3** | **SMOTE / Cost-Sensitive Retraining for Fatal Detection** | Combines oversampling techniques with the balanced Random Forest approach to maximize recall on rare `Fatal` incidents in future iterations. |

---

## 🛠️ Tech Stack & Skills Demonstrated

| Area | Tools / Skills |
| :--- | :--- |
| **Programming & Analysis** | Python 3.x, Pandas, NumPy, Jupyter Notebook |
| **Database & Querying** | SQLite (`sqlite3`), SQL (`COUNT`, `GROUP BY`, `ORDER BY`), Data Cleaning & Imputation |
| **Data Visualization** | Matplotlib, Seaborn (Countplots, Confusion Matrix Heatmaps) |
| **Machine Learning** | Scikit-learn (`LabelEncoder`, Stratified Split, `DecisionTreeClassifier`, `RandomForestClassifier`, Classification Report), Joblib Serialization |
| **Analytical Skills** | Exploratory Data Analysis (EDA), Imbalanced Classification Evaluation, End-to-End ML Packaging |

---

## 📁 Repository Structure

```text
Road-Accident-Severity-Predictions-/
├── graphs/
│   ├── severity_distribution.png            # Target class distribution chart
│   ├── weather_analysis.png                 # Accidents by weather condition
│   ├── vehicle_analysis.png                 # Accidents by vehicle type
│   ├── road_condition_analysis.png          # Accidents by road surface condition
│   └── best_model_confusion_matrix.png      # Classification confusion matrix
├── Road_Accident_Severity_Prediction.ipynb  # End-to-end Python, SQL & ML notebook
├── road_accident.db                         # SQLite database (auto-generated)
├── road_accident_model.pkl                  # Serialized ML model & encoders (auto-generated)
└── README.md                                # Project documentation
```

---



## ▶️ How to Run

### 1. Clone the Repository
```bash
git clone https://github.com
cd Road-Accident-Severity-Predictions-
```

### 2. Install Dependencies
```bash
pip install pandas numpy scikit-learn matplotlib seaborn joblib
```

### 3. Add the Dataset
Place your accident dataset (`.csv` file) in the root project folder *(update the CSV filename in the notebook if needed)*.

### 4. Run the Notebook
```bash
jupyter notebook Road_Accident_Severity_Prediction.ipynb
```

---

## 👨‍💻 About the Author

**Jaypal Prajapati**  
Data Engineer & Analyst | PGCP-DBDA (CDAC Noida) • M.Sc. Mathematics

* **LinkedIn:** [linkedin.com/in/jaypal-prajapati](www.linkedin.com/in/jaypal-prajapati)
* **GitHub:** [https://github.com](https://github.com/jaypalprajapati532)
* **Email:** [jaypalprajapati532@gmail.com](jaypalprajapati532@gmail.com)
* **Mobile:** [08934885558]( 08934885558)

⭐ *If you found this project useful, please star the repository!*


