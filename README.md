#  Titanic Survival Analysis using Python

#  Project Overview

This project analyzes the famous Titanic dataset using Python. The objective is to clean the dataset, perform Exploratory Data Analysis (EDA), visualize survival patterns, and extract meaningful insights. This project was completed as part of a **Data Science with Python Internship – Task 2**.

---

##  Objectives

* Load the Titanic dataset.
* Clean missing values and prepare the data.
* Analyze passenger survival patterns.
* Create meaningful visualizations.
* Draw insights from the analysis.

---

##  Dataset

* **Dataset:** Titanic - Machine Learning from Disaster
* **Source:** Kaggle
* **Records:** 891 Passengers
* **Features:** 12 Columns

---

##  Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

##  Data Cleaning

* Filled missing values in the **Age** column using the median.
* Filled missing values in the **Embarked** column using the mode.
* Removed the **Cabin** column because it contained a large number of missing values.
* Checked for and removed duplicate records (if any).

---

##  Exploratory Data Analysis (EDA)

The following analyses were performed:

* Passenger Gender Distribution
* Survival Count
* Survival Rate by Gender
* Survival Rate by Passenger Class
* Passenger Age Distribution
* Age Distribution by Survival

---

##  Visualizations

* Bar Chart – Survival Rate by Gender
* Bar Chart – Survival Rate by Passenger Class
* Histogram – Passenger Age Distribution
* Count Plot – Survival Count
* Count Plot – Passenger Gender Distribution
* Box Plot – Age Distribution by Survival

---

##  Key Insights

* Female passengers had a significantly higher survival rate than male passengers.
* First Class passengers had the highest survival rate among all passenger classes.
* Third Class passengers had the lowest survival rate.
* Most passengers were between 20 and 40 years of age.
* More passengers did not survive than survived.
* Gender and passenger class were the strongest factors influencing survival.

---

##  Project Structure

```text
Titanic-Survival-Analysis/
│── Titanic_Task2.ipynb
│── train.csv
│── Titanic_Cleaned.csv
│── README.md
│── requirements.txt
│── images/
│   ├── survival_gender.png
│   ├── survival_class.png
│   ├── age_distribution.png
│   ├── survival_count.png
│   ├── gender_distribution.png
│   └── age_boxplot.png
```

---

##  How to Run the Project

1. Clone this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open `Titanic_Task2.ipynb` in Jupyter Notebook or VS Code.
4. Run all cells to reproduce the analysis and visualizations.

---

##  Skills Demonstrated

* Data Cleaning
* Exploratory Data Analysis (EDA)
* Data Visualization
* Statistical Analysis
* Business Insight Generation
* Python Programming
* GitHub Documentation

---

##  Conclusion

This project demonstrates how Python can be used to clean, analyze, and visualize real-world datasets. The analysis revealed that **gender** and **passenger class** played a significant role in passenger survival during the Titanic disaster, while age also showed noticeable survival patterns.

---

 If you found this project useful, feel free to star this repository.
