# 🎓 Student Lifestyle Analysis & GPA Prediction

## 📖 Project Overview
This project analyzes how students’ lifestyle habits — such as study time, sleep duration, socializing, physical activity, and extracurricular involvement — influence their **academic performance (GPA)** and **mental well-being**.

The analysis provides insights into how lifestyle balance and time management impact academic success.

---

## 📊 Dataset Information
**Dataset Name:** Student Lifestyle Dataset  
**License:** ODC Public Domain Dedication and License (PDDL)  
**File:** `student_lifestyle_dataset.csv`

### Columns Description
| Column | Description |
|--------|-------------|
| Student_ID | Unique identifier for each student |
| Study_Hours_Per_Day | Average study hours per day |
| Extracurricular_Hours_Per_Day | Hours spent on clubs, arts, or sports |
| Sleep_Hours_Per_Day | Average daily sleep duration |
| Social_Hours_Per_Day | Time spent on social activities |
| Physical_Activity_Hours_Per_Day | Daily exercise hours |
| GPA | Grade Point Average (academic performance) |
| Stress_Level | Categorical (Low, Moderate, High) |

---

## 🧹 Data Cleaning & Preprocessing
- ✅ Removed duplicates → **0 found**
- ✅ No missing values detected
- ✅ Converted all columns to appropriate numeric types
- ✅ Capped outliers in `Physical_Activity_Hours_Per_Day` at **11.65 hours**

---

## 📈 Exploratory Data Analysis
- **Distribution:** Most variables are balanced; GPA follows a normal distribution (mean ≈ 3.0–3.5).  
- **Outliers:** Detected and capped for physical activity hours.  
- **Correlation Highlights:**
  - Study hours ↗ GPA (**r = 0.73**)
  - Sleep ↗ Slightly improves GPA
  - Social & Physical activities ↘ Slight negative relation

---

## 🤖 Model Building
A **Linear Regression** model was built to predict **GPA** using lifestyle variables.

**Input Features:**
- Study_Hours_Per_Day  
- Extracurricular_Hours_Per_Day  
- Sleep_Hours_Per_Day  
- Social_Hours_Per_Day  
- Physical_Activity_Hours_Per_Day  

**Target Variable:** GPA

**Performance Metrics:**
- R² Score → **0.55**
- RMSE → **0.205**

**Coefficient Insights:**
| Feature | Coefficient | Effect |
|----------|--------------|--------|
| Study_Hours_Per_Day | +0.1377 | Strong positive |
| Extracurricular_Hours_Per_Day | -0.0262 | Slight negative |
| Sleep_Hours_Per_Day | -0.0195 | Weak negative |
| Social_Hours_Per_Day | -0.0155 | Slight negative |
| Physical_Activity_Hours_Per_Day | -0.0160 | Slight negative |

---

## 💡 Key Insights
- 📘 **Study hours** are the strongest predictor of academic performance.  
- 😴 **Adequate sleep** improves consistency and focus.  
- ⚽ **Overdoing physical or social activities** may reduce academic performance slightly.  
- ⚖️ A **balanced lifestyle** leads to better GPA and lower stress.

---

## 📂 Project Files
- `Student_Lifestyle_Analysis.csv` - Csv contains the data
- `Student_Lifestyle_Analysis.ipynb` — Jupyter Notebook containing the code, data analysis, and visualizations.  
- `Student_Lifestyle_Analysis_Notes.docx` — Detailed documentation of the study, methodology, and results.

---

## 🧠 Conclusion
Students who maintain regular study habits and adequate rest tend to achieve higher academic performance.  
Balance is key — managing time between academics, rest, and activities promotes both success and well-being.

---

## 👩‍💻 Author
**Mathe SriLatha**

*“Academic excellence doesn’t come from studying all the time — it comes from balancing study, rest, and healthy habits.”*
