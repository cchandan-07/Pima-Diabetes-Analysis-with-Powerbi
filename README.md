# Medical Diagnosis Analysis – Power BI Dashboard

This project is an end-to-end **Power BI dashboard** built on a diabetes medical diagnosis dataset.  
The goal is to explore how medical factors such as **Age, BMI, Glucose, Blood Pressure, Insulin, Skin Thickness,** and **Pregnancies** relate to **diabetes outcomes**.

The dashboard is designed to be **interactive, visual, and easy to understand** for both technical and non-technical users.

---

## 🩺 Project Overview

- Analyzed a diabetes dataset to identify patterns and risk factors.
- Built a **Medical Diagnosis Analysis** dashboard using **Power BI Desktop**.
- Focused on understanding how different clinical measurements influence the likelihood of diabetes.
- Implemented clean data preparation, calculated metrics with DAX, and interactive visuals for exploration.

---

## 📂 Dataset

- File: `diabetes.csv`
- Example columns:
  - `Pregnancies`
  - `Glucose`
  - `BloodPressure`
  - `SkinThickness`
  - `Insulin`
  - `BMI`
  - `DiabetesPedigreeFunction`
  - `Age`
  - `Outcome` (0 = Non-diabetic, 1 = Diabetic)

> The dataset is used for educational and analytical purposes only.

---

## 🛠 Tools & Technologies

- **Power BI Desktop**
- **Power Query** – data cleaning and transformation  
- **DAX (Data Analysis Expressions)** – measures and calculated fields  
- Basic statistics and data visualization concepts

---

## 📊 Dashboard Features

The report includes several interactive visuals, such as:

- **Diabetes Outcome Distribution**  
  - Pie / bar chart showing diabetic vs non-diabetic counts.
- **BMI vs Outcome**  
  - Column / bar chart comparing BMI across outcomes.
- **Age vs Glucose Scatter Plot**  
  - Visualizes the relationship between age and glucose levels.
- **KPI Cards**  
  - Total patients  
  - Total diabetes cases  
  - Diabetes rate (%)
- **Slicers / Filters**
  - Age
  - BMI
  - Pregnancies
  - Glucose

These elements allow users to filter the data and explore risk patterns across different groups.

---

## 🧮 Key DAX Measures

Some of the main measures created in this project include:

```DAX
Total Patients = COUNTROWS('diabetes')

Diabetes Cases = SUM('diabetes'[Outcome])

Non Diabetes Cases = [Total Patients] - [Diabetes Cases]

Diabetes Rate = DIVIDE([Diabetes Cases], [Total Patients])
