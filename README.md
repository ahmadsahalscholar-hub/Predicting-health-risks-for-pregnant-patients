# Predicting Health Risks for Pregnant Patients

This project applies Machine Learning classification models to predict maternal health risk levels during pregnancy. By analyzing key physiological and vital sign indicators, the model aims to support early risk stratification into **Low Risk**, **Mid Risk**, and **High Risk** categories.

---

## 📂 Repository Structure

* `Predicting_health_risks_for_pregnant_patients.ipynb` — Main Jupyter Notebook containing exploratory data analysis (EDA), data preprocessing, model training, and performance evaluation.
* `Maternal Health Risk Data Set.csv` — Dataset containing physiological measurements and corresponding maternal risk levels.
* `README.md` — Project documentation.

---

## 📊 About the Dataset

The dataset (`Maternal Health Risk Data Set.csv`) contains **1,014 records** across 7 clinical and demographic attributes:

* **Age:** Age in years when a woman is pregnant.
* **SystolicBP:** Upper value of Blood Pressure in mmHg.
* **DiastolicBP:** Lower value of Blood Pressure in mmHg.
* **BS:** Blood Glucose levels in terms of a molar concentration (`mmol/L`).
* **BodyTemp:** Body temperature in degrees Fahrenheit (`°F`).
* **HeartRate:** A normal resting heart rate in beats per minute (`bpm`).
* **RiskLevel (Target):** Predicted risk intensity level during pregnancy (`low risk`, `mid risk`, `high risk`).

---

## ⚙️ Workflow Pipeline

1. **Exploratory Data Analysis (EDA) & Preprocessing**
   * Inspecting dataset structure, summary statistics, missing values, and duplicate records.
   * Visualizing feature distributions and correlations across risk levels.
   * Encoding the multi-class target variable (`RiskLevel`) and scaling numerical features.
   * Splitting the dataset into training and testing sets.


---

## ⚠️ Disclaimer

This project is intended solely for educational, research, and portfolio purposes. The predictive models presented here are not validated clinical tools and should not replace professional medical diagnosis or healthcare advice.

---

## 🚀 How to Run the Project

1. Clone this repository:
   ```bash
   git clone https://github.com/ahmadsahalscholar-hub/Predicting-health-risks-for-pregnant-patients
   ```
2. Install the required Python libraries:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn
   ```
3. Open and run all cells in `Predicting_health_risks_for_pregnant_patients.ipynb` using Jupyter Notebook or Google Colab.
