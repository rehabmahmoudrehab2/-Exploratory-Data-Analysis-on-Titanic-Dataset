🛳 Exploratory Data Analysis — Titanic Dataset

Dataset: Titanic: Machine Learning from Disaster (Kaggle)

Goal: Explore and visualize the Titanic dataset to understand patterns affecting passenger survival.

🔍 Steps Performed

Data Cleaning:

Handled missing values (notably in Age, Cabin, and Embarked).

Converted categorical data (Sex, Embarked) into numerical form.

Exploratory Insights:

Missing data heatmap shows heavy nulls in Cabin and moderate in Age and Embarked.

Strong correlation between SibSp and Parch (≈ 0.41) indicates family-based travel patterns.

Pclass and Age are negatively correlated, suggesting lower-class passengers were generally younger.

Survived shows moderate negative correlation with Pclass (≈ -0.34), meaning higher-class passengers had better survival rates.

📊 Visualizations

Missing Data Heatmap: Highlights null patterns in the dataset.

Correlation Heatmap: Displays numeric relationships among key features.

Bar Charts (Bonus): Show survival rates by gender and passenger class.

🧰 Tools & Libraries

Python, Pandas, NumPy

Matplotlib, Seaborn
