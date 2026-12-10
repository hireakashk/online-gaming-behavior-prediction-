 Online Gaming Behaviour Prediction

In this project, I analyzed an online gaming dataset of 40,034 players to understand what factors influence player engagement and built a machine learning model to predict whether a player's engagement level is Low, Medium, or High.

Dataset Overview

The dataset contains 40,034 rows and 13 columns, including player demographics (Age, Gender, Location) and gameplay metrics (GameGenre, PlayTimeHours, InGamePurchases, GameDifficulty, SessionsPerWeek, AvgSessionDurationMinutes, PlayerLevel, and AchievementsUnlocked).
During initial checks, I confirmed there were no missing values or duplicate rows. I dropped the PlayerID column before training the model since it is just an identifier.

Tools Used

• Python
• Pandas & NumPy (data exploration and cleaning)
• Matplotlib & Seaborn (data visualization)
• Scikit-Learn (preprocessing pipeline, Decision Tree, GridSearchCV)

Exploratory Data Analysis (EDA)

• Around 48.4% of the players fall into the Medium engagement category, while Low and High engagement groups make up roughly 25.8% each.
• Gameplay frequency (SessionsPerWeek) and total hours played (PlayTimeHours) showed the clearest relationship with higher engagement levels.
• Demographic features like Gender and GameGenre had almost uniform engagement across all groups.

Modeling & Results

I split the data into 80% training and 20% testing sets, and used a Scikit-Learn Pipeline with ColumnTransformer to handle scaling (StandardScaler) and encoding (OneHotEncoder) together.
• Initial Decision Tree: Reached 100% accuracy on the training set but 83.34% on the test set, which showed clear overfitting.
• Tuned Decision Tree: Using GridSearchCV (criterion='entropy', max_depth=10, min_samples_split=20), I pruned the tree to fix the overfitting. This brought the training accuracy to 92.23% and improved the test accuracy to 90.08% (with an ROC-AUC score of 0.93).

Takeaways & Suggestions

• Since weekly sessions strongly drive engagement, introducing weekly login rewards or streak bonuses could help keep players active.
• Almost half of the player base is in the Medium tier; offering small milestone rewards or starter bundles can help convert them into High-engagement players.
• Players with declining session durations can be flagged early using this model for re-engagement notifications.

How to Run

1. Install the required libraries:
pip install pandas numpy matplotlib seaborn scikit-learn
2. Open and run Online Gaming Behaviour Project.ipynb in Jupyter Notebook.
