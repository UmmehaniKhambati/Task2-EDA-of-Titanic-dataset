# Task2-EDA-of-Titanic-dataset
Exploratory Data Analysis (EDA)

# Dataset
- Source  : [Kaggle - Titanic Dataset](https://www.kaggle.com/datasets/yasserh/titanic-dataset)
- Features analyzed  : Age, Fare, Pclass, Sex, Survived, SibSp, Parch

#  Tools & Libraries Used
- Python (Google Colab)
- Pandas   – Data manipulation  
- NumPy   – Numerical operations  
- Matplotlib & Seaborn   – Visualization  
- Plotly   – (optional) interactive charts

#  EDA Steps Performed

1. Data Overview
- Used `.info()` and `.describe()` to explore dataset shape, types, and missing values.
- Missing values found in: `Age`, `Cabin`, and `Embarked`.

2. Visualizations
- Histograms  : Showed distributions of `Age`, `Fare`
- Boxplots  : Identified outliers in `Fare`, `Age`, `SibSp`, and `Parch`
- Correlation Matrix & Heatmap  : Revealed relationship between features
- Pairplot  : Visualized interactions between features and survival
- Scatterplot (Age vs Fare)  : Checked for visible trends

#  Patterns, Trends, and Anomalies
 Survival Rate by Gender
- Females had a significantly higher survival rate (~74%)
- Males had a much lower survival rate (~19%)
Inference : Gender played a key role in survival chances — females were prioritized during evacuation.

Fare by Passenger Class
- 1st Class  : Highest average fare (~₹84)
- 2nd Class  : Moderate fare (~₹20)
- 3rd Class  : Lowest fare (~₹13)
 Inference  : Higher classes paid more and were more likely to survive.

 Outliers in Fare and Family Size
- The `Fare`column showed strong   outliers  , with some passengers paying more than ₹500.
- `SibSp` and `Parch` showed that most people traveled alone or with one relative.
- A few had very large families onboard (up to 8 siblings/spouses or 6 parents/children).
Inference  : The dataset includes rare cases of large families and high-ticket fares

Age and Fare Relationship
- Visual analysis using scatterplots showed   no strong pattern   between `Age` and `Fare`.
- Older passengers did not consistently pay higher or lower fares.
Inference : Age and Fare are not strongly correlated.

Age and Survival Rate
- Overall correlation between `Age` and `Survived` was weak (~ –0.08), meaning age alone did not strongly affect survival.
