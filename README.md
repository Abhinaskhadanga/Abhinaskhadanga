# Abhinas Khadanga

**Data Scientist · Machine Learning Engineer**  
Full-Stack Developer · Odisha, India

I build machine learning tools that let people compare models and inspect individual predictions. My projects combine Python and scikit-learn for model evaluation with Streamlit and React for interactive data visualization.

[Try ML Lab](https://ml-lab.abhinaskhadanga631.workers.dev/#models) · [Portfolio](https://abhinas-portfolio.abhinaskhadanga.workers.dev/) · [LinkedIn](https://www.linkedin.com/in/abhinas-khadanga)

## Data science & machine learning

### [BikeDemand](https://github.com/Abhinaskhadanga/BikeDemand) · Time series forecasting and explainable ML

I compared three regression models with simple baselines for next-day bike rentals in Washington, DC. Over 92 test days, Huber regression reduced mean absolute error by **6.2%** compared with using yesterday’s count. My [SQL analysis](https://github.com/Abhinaskhadanga/BikeDemand/blob/main/analysis.sql) shows the gain came from October. The baseline did better in November and December.

[![Q4 2012 bike rentals. Average absolute error was 892 rides per day for Huber regression and 952 for yesterday’s count.](https://raw.githubusercontent.com/Abhinaskhadanga/BikeDemand/main/backtest.svg)](https://github.com/Abhinaskhadanga/BikeDemand#where-the-model-failed)

The [FastAPI replay](https://github.com/Abhinaskhadanga/BikeDemand#run-the-replay) runs locally with Docker. Select October 29 to see how SHAP explains the model’s largest miss.

### [ML Lab](https://github.com/Abhinaskhadanga/ML-LAB) · Interactive regression experiments

I built a browser-based Python workspace where learners can change the data, fit models and trace prediction errors. In the [model comparison lab](https://ml-lab.abhinaskhadanga631.workers.dev/#models), switch **Straight line** to **Curved trend**. Linear regression fits the line exactly, while K-nearest neighbors gives the lowest mean absolute error on the curve.

![Mean absolute error on five test points. On the line, linear regression scores 0.00 and three-nearest neighbors scores 1.33. On the curve, they score 8.61 and 2.18 respectively.](assets/model-comparison.svg)

### [PeopleLens](https://github.com/Abhinaskhadanga/hr_attrition_Dashoard_Random_Forest) · Classification under class imbalance

I built a Streamlit dashboard to explore 1,470 employee records and examine a random forest classifier. The forest classified 257 of 294 test records correctly (**87.41% accuracy**). Predicting “stay” for everyone would have classified 255 correctly.

The forest detected **3 of 39 departures** with one false alarm. My [gradient boosting notebook](https://github.com/Abhinaskhadanga/hr_attrition_app/blob/main/GradientBoosting_Tree.ipynb) reports nine detections with six false alarms. The comparison shows how higher recall can come at the cost of lower precision. Both models are for exploratory analysis only.

### [Loan approval classification](https://github.com/Abhinaskhadanga/SVM/blob/main/DS3_SVM.ipynb) · Support vector machines

I used `GridSearchCV` to tune linear and RBF kernels with five-fold cross-validation. The selected SVM averaged **81.86% accuracy** across validation folds and scored **76.42%** on 123 held-out examples.

## Full-stack software engineering

- **[Projex / OPMES](https://github.com/Abhinaskhadanga/OPMES)** · I built a project review workflow for students, supervisors, evaluators and administrators using React, Java, Spring Boot and MySQL. GitHub Actions checks that submissions and grades remain available after the containers are rebuilt.
- **[Vynk](https://github.com/Abhinaskhadanga/Vynk)** · I developed messaging, screen sharing and WebRTC calling features for Android and the web. The [browser benchmarks](https://github.com/Abhinaskhadanga/Vynk/blob/main/PERFORMANCE.md) compare startup and chat latency under simulated network conditions.

## Technical skills

| Area | Tools and methods |
| --- | --- |
| Data analysis | Python, SQL, pandas, NumPy, Jupyter, Plotly |
| Machine learning | scikit-learn, feature preprocessing, hyperparameter tuning, cross-validation, error analysis |
| Application development | Streamlit, React, JavaScript, Java, Spring Boot, REST APIs, MySQL |
| Testing and delivery | Git, Docker Compose, GitHub Actions, integration testing |

[Connect on LinkedIn](https://www.linkedin.com/in/abhinas-khadanga) to discuss data science, ML engineering or full-stack projects.
