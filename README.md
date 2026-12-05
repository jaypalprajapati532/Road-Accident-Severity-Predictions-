# 🚗 Road Accident Severity Prediction

**End-to-end Data Analytics & Machine Learning pipeline: Python ETL → SQLite Database → SQL & Python EDA → Visualizations → ML Severity Classification**

![Python](https://shields.io)
![SQLite](https://shields.io)
![Pandas](https://shields.io)
![Scikit-Learn](https://shields.io)
![Jupyter](https://shields.io)

**3 Severity Classes (`Slight`, `Serious`, `Fatal`) · Multi-Factor Risk Analysis · Automated SQLite Storage · Trained ML Artifact (`.pkl`)**

📓 [Main ML & Analytics Notebook](Road_Accident_Severity_Prediction.ipynb) • 📊 [Generated Visualizations](graphs/)

---

## 📌 Table of Contents
* [Business & Safety Problem](#-business--safety-problem)
* [Project Pipeline & Architecture](#-project-pipeline--architecture)
* [Project Walkthrough](#-project-walkthrough)
* [Key Focus Areas & Insights](#-key-focus-areas--insights)
* [Real-World Use Case & Recommendations](#-real-world-use-case--recommendations)
* [Tech Stack & Skills Demonstrated](#-tech-stack--skills-demonstrated)
* [Repository Structure](#-repository-structure)
* [How to Run](#-how-to-run)
* [About the Author](#-about-the-author)

---

## 🎯 Business & Safety Problem

Road traffic accidents result in significant human and economic costs, yet raw incident logs are often messy, fragmented, and underutilized for proactive safety planning. Traffic authorities and safety analysts need a data-driven way to understand high-risk conditions and estimate accident severity rapidly.

**This project answers three core questions:**
1. **📊 Pattern Discovery:** Which environmental, road surface, and lighting conditions correlate most strongly with severe accidents?
2. **🗄️ Structured Querying:** How can raw CSV accident logs be cleaned and stored in a relational database for fast, repeatable SQL reporting?
3. **🤖 Predictive Risk Assessment:** Can we accurately classify whether a new incident will be **Slight**, **Serious**, or **Fatal** based on immediate incident parameters?

---

## 🏗️ Project Pipeline & Architecture

```text
Raw CSV Dataset ──▶ Python Data Cleaning ──▶ SQLite Database (road_accident.db)
                                                    │
       ┌────────────────────────────────────────────┴────────────────────────────────────────────┐
       ▼                                                                                         ▼
SQL & Pandas EDA + Charts (graphs/)                                     Scikit-Learn Training (Decision Tree & Random Forest)
                                                                                                 │
                                                                                                 ▼
                                                                              Saved Model (road_accident_model.pkl) ──▶ Severity Prediction
```

---

## 🔍 Project Walkthrough

### 🐍 Step 1: Data Cleaning & SQLite Storage
`Road_Accident_Severity_Prediction.ipynb` → `road_accident.db`
* Ingested raw historical accident records from CSV format using **Pandas**.
* Handled missing values, removed duplicate entries, and standardized categorical columns for consistent analysis.
* Loaded the cleaned dataset into a lightweight **SQLite** database (`road_accident.db`) to enable structured relational querying.

### 📈 Step 2: SQL & Python Exploratory Data Analysis (EDA)
`Road_Accident_Severity_Prediction.ipynb` → `graphs/`
* Executed **SQL queries** directly against SQLite to extract baseline metrics, total accident counts, and severity-wise aggregations.
* Used **Pandas** and **NumPy** to calculate percentage breakdowns and multi-factor distributions across weather, lighting, road conditions, vehicle types, and casualty counts.
* Built clear visual charts using **Matplotlib** and **Seaborn**, exporting them to the `graphs/` directory.

### 🤖 Step 3: Machine Learning Classification & Serialization
`Road_Accident_Severity_Prediction.ipynb` → `road_accident_model.pkl`
* Engineered and selected key predictive features: *weather conditions, road surface, lighting, vehicle type, number of vehicles, and number of casualties*.
* Trained and evaluated **Decision Tree** and **Random Forest** classification models using **Scikit-learn**.
* Serialized the trained model using **Joblib** (`road_accident_model.pkl`) so it can immediately predict the severity (**Slight**, **Serious**, or **Fatal**) of unseen accident scenarios.

---

## 🧠 Key Focus Areas & Insights

* **Multi-Factor Risk Correlation:** Evaluates how combinations of adverse weather, poor lighting, and wet road surfaces shift accident outcomes from *Slight* to *Serious/Fatal*.
* **Vehicle & Casualty Dynamics:** Analyzes how vehicle involvement counts and casualty numbers act as strong indicators of overall incident severity.
* **End-to-End Reproducibility:** Combines SQL reporting, visual EDA, and serialized ML inference inside a single modular workflow.

---

## 🚀 Real-World Use Case & Recommendations

| # | Application / Action | Expected Impact |
| :--- | :--- | :--- |
| **1** | **Emergency Dispatch Prioritization** | Uses predicted severity (`Serious` / `Fatal`) to prioritize ambulance and trauma response during high-risk weather/lighting windows. |
| **2** | **High-Risk Corridor Monitoring** | Identifies road surface and lighting combinations linked to severe crashes to guide targeted street lighting and road maintenance. |
| **3** | **Proactive Traffic Advisories** | Triggers automated driver alerts when real-time weather and road conditions match high-severity risk profiles. |

---

## 🛠️ Tech Stack & Skills Demonstrated

| Area | Tools / Skills |
| :--- | :--- |
| **Programming & Analysis** | Python 3.x, Pandas, NumPy, Jupyter Notebook |
| **Database & Querying** | SQLite (`sqlite3`), SQL Aggregations, Data Cleaning & Deduplication |
| **Data Visualization** | Matplotlib, Seaborn |
| **Machine Learning** | Scikit-learn (Decision Tree, Random Forest), Classification Modeling, Joblib Serialization |
| **Analytical Skills** | Exploratory Data Analysis (EDA), Feature Selection, Risk Assessment, Storytelling |

---

## 📁 Repository Structure

```text
Road-Accident-Severity-Predictions-/
├── graphs/                                  # Generated EDA & trend visualizations
├── Road_Accident_Severity_Prediction.ipynb  # Main notebook (Data cleaning, SQL, EDA & ML)
├── road_accident.db                         # SQLite database (generated)
├── road_accident_model.pkl                  # Saved ML model artifact (generated)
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


