# 🚗 Road Accident Severity Prediction

An end-to-end Data Analytics and Machine Learning project that predicts road accident severity (**Slight**, **Serious**, or **Fatal**) based on environmental, road, and vehicle conditions. This project demonstrates a complete data pipeline—from raw data cleaning and SQLite database storage to SQL/Python exploratory analysis, visualization, and predictive modeling.

---

## 📌 Key Features

* **Data Cleaning & Preprocessing:** Handles missing values, removes duplicate records, and prepares features for modeling.
* **Relational Database Storage:** Stores cleaned data in a lightweight **SQLite** database for structured querying.
* **SQL & Python Exploratory Analysis:** Combines SQL queries (for quick aggregations and severity counts) with **Pandas** (for deeper statistical distributions and percentage breakdowns).
* **Data Visualization:** Generates clear, insightful charts using **Matplotlib** and **Seaborn** to uncover accident trends.
* **Machine Learning Classification:** Trains and evaluates **Decision Tree** and **Random Forest** classifiers to predict accident severity, saving the best model using **Joblib**.

---

## 🛠️ Tech Stack

* **Language:** Python 3.x
* **Data Manipulation & Analysis:** Pandas, NumPy, SQL
* **Database:** SQLite (`sqlite3`)
* **Data Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-learn, Joblib
* **Environment:** Jupyter Notebook

---

## 📂 Project Structure

```text
road-accident-severity-prediction/
├── graphs/                                  # Generated charts and visualizations
├── Road_Accident_Severity_Prediction.ipynb  # Main Jupyter Notebook (EDA, SQL, & ML pipeline)
├── road_accident.db                         # SQLite database (auto-generated)
├── road_accident_model.pkl                  # Saved ML model artifact (auto-generated)
└── README.md                                # Project documentation
```

---

## ⚙️ End-to-End Workflow

1. **Data Ingestion:** Loads raw historical accident records from a CSV file.
2. **Data Cleaning:** Imputes missing values and eliminates duplicate entries to ensure data integrity.
3. **Database Integration:** Exports the cleaned dataset into a local SQLite database (`road_accident.db`).
4. **Exploratory Data Analysis (SQL & Python):** Executes SQL queries for baseline metrics and uses Pandas to analyze severity distributions across weather, lighting, and road conditions.
5. **Visualization:** Saves high-resolution visual insights inside the `graphs/` directory.
6. **Model Training & Serialization:** Trains Decision Tree and Random Forest models using features such as *weather, road surface, lighting, vehicle type, number of vehicles, and casualties*, then exports the trained model (`road_accident_model.pkl`).
7. **Inference:** Accepts new accident parameters and predicts the severity class (**Slight**, **Serious**, or **Fatal**).

---

## ▶️ Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/road-accident-severity-prediction.git
cd road-accident-severity-prediction
```

### 2. Install Dependencies
```bash
pip install pandas numpy scikit-learn matplotlib seaborn joblib
```

### 3. Add the Dataset
Place your accident dataset (`.csv` file) inside the root project directory *(update the file path in the notebook if necessary)*.

### 4. Run the Notebook
```bash
jupyter notebook Road_Accident_Severity_Prediction.ipynb
```

---

## 📊 Real-World Use Case

By inputting real-time or hypothetical road and environmental conditions (e.g., *rainy weather, dark lighting, wet road surface, 2 vehicles, 1 casualty*), the model classifies the expected severity level. This enables **traffic authorities, urban planners, and road safety analysts** to identify high-risk scenarios, allocate emergency response resources faster, and design proactive safety interventions.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE) for learning, portfolio, and research purposes.

