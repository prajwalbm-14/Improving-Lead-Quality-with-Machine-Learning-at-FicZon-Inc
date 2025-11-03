# 🧠 Improving Lead Quality with Machine Learning at FicZon Inc

## 📋 Project Overview
This project, **PRCL-0019**, focuses on enhancing lead quality prediction using advanced **machine learning models** at **FicZon Inc**.  
The goal is to automate lead categorization into *High Potential* and *Low Potential* leads, reducing manual effort, improving sales team productivity, and increasing overall conversion rates.

---

## 🎯 Objectives
1. Analyze sales data to extract key insights and trends.  
2. Build a predictive model that classifies leads based on potential.  
3. Reduce manual dependency in lead categorization.  
4. Improve sales efficiency through data-driven prioritization.  
5. Enhance conversion rates by focusing on high-potential leads.  

---

## 🧩 Dataset
- **Source:** Internal company database (FicZon Inc.)
- **Type:** Structured sales and lead data  
- **Features:** Customer demographics, engagement data, sales touchpoints, etc.  
- **Target Variable:** Lead Category (High Potential / Low Potential)

---

## ⚙️ Technologies Used
| Category | Tools / Libraries |
|-----------|-------------------|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, TensorFlow, Keras |
| Database Connection | MySQL Connector |
| Environment | Jupyter Notebook |

---

## 🔍 Model Development
The following machine learning models were developed and evaluated:
- Logistic Regression  
- Support Vector Machine (SVM)  
- Decision Tree Classifier  
- Random Forest Classifier  
- Gradient Boosting Classifier  
- Artificial Neural Network (ANN)

Each model was trained using **cross-validation** and **hyperparameter tuning** for optimal performance.

---

## 📊 Model Performance Summary

| Model | Accuracy Score |
|--------|----------------|
| Hyperparameter Logistic Regression | **83.74%** |
| Hyperparameter RandomForestClassifier | 83.69% |
| Hyperparameter Tuned ANN | 83.60% |
| GradientBoostingClassifier | 83.51% |
| Support Vector Machine (SVM) | 83.51% |
| Random Forest Classifier | 82.57% |
| Logistic Regression | 82.57% |
| Hyperparameter DecisionTreeClassifier | 81.81% |
| DecisionTreeClassifier | 71.65% |

➡️ **Best Model:** *Hyperparameter Tuned Logistic Regression (83.74%)*

---

## 🧠 Key Insights
- Hyperparameter tuning significantly improved model accuracy.  
- Ensemble models (Random Forest, Gradient Boosting) outperformed base models.  
- Logistic Regression achieved the highest accuracy after optimization.  
- The model effectively supports data-driven decision-making for lead prioritization.  

---

## ⚠️ Challenges Faced
1. Handling missing and inconsistent data.  
2. Identifying relevant features influencing lead potential.  
3. Dealing with class imbalance in the dataset.  
4. Preventing overfitting during model training.  
5. Selecting optimal hyperparameters.  
6. Translating model predictions into business insights.

---

## 📈 Conclusion
The project successfully applied machine learning to automate lead categorization at FicZon Inc., achieving a high accuracy rate and improving sales decision-making. The predictive model enables the sales team to focus efforts on high-potential leads, enhancing productivity and conversion rates. This initiative demonstrates how **data-driven analytics** can transform traditional business operations into efficient, insight-based processes.

---

## 🚀 Future Scope
- Integration of real-time prediction system with CRM tools.  
- Implementation of deep learning models for improved accuracy.  
- Continuous retraining with live sales data for better adaptability.  
- Deployment as an interactive web dashboard for sales analytics.

---

## 📚 References
1. Géron, A. (2023). *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow*. O’Reilly Media.  
2. Chollet, F. (2018). *Deep Learning with Python*. Manning Publications.  
3. Wes McKinney. (2018). *Python for Data Analysis* (2nd ed.). O’Reilly Media.  
4. Pedregosa, F. et al. (2011). *Scikit-learn: Machine Learning in Python*. JMLR, 12, 2825–2830.  
5. Waskom, M. L. (2021). *Seaborn: Statistical Data Visualization*. JOSS, 6(60), 3021.  
6. FicZon Inc. (2024). *Internal Sales and Lead Data Report – Project PRCL-0019*.  

---

## 🧑‍💻 Author
**Prajwal B.M**  
Certified Data Science Professional – IABAC  
📧 *[your email if you want]*  
