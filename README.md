<h1>Online Gaming Behaviour Prediction</h1>
<p>In this project, I analyzed an online gaming dataset of 40,034 players to understand what factors influence player engagement and built a machine learning model to predict whether a player's engagement level is Low, Medium, or High.</p>

<h2>Dataset Overview</h2>
<p>The dataset contains 40,034 rows and 13 columns, including player demographics (Age, Gender, Location) and gameplay metrics (GameGenre, PlayTimeHours, InGamePurchases, GameDifficulty, SessionsPerWeek, AvgSessionDurationMinutes, PlayerLevel, and AchievementsUnlocked).</p>
<p>During initial checks, I confirmed there were no missing values or duplicate rows. I dropped the <code>PlayerID</code> column before training the model since it is just an identifier.</p>

<h2>Tools Used</h2>
<ul>
  <li>Python</li>
  <li>Pandas &amp; NumPy (data exploration and cleaning)</li>
  <li>Matplotlib &amp; Seaborn (data visualization)</li>
  <li>Scikit-Learn (preprocessing pipeline, Decision Tree, GridSearchCV)</li>
</ul>

<h2>Exploratory Data Analysis (EDA)</h2>
<ul>
  <li>Around 48.4% of the players fall into the Medium engagement category, while Low and High engagement groups make up roughly 25.8% each.</li>
  <li>Gameplay frequency (<code>SessionsPerWeek</code>) and total hours played (<code>PlayTimeHours</code>) showed the clearest relationship with higher engagement levels.</li>
  <li>Demographic features like <code>Gender</code> and <code>GameGenre</code> had almost uniform engagement across all groups.</li>
</ul>

<h2>Modeling &amp; Results</h2>
<p>I split the data into 80% training and 20% testing sets, and used a Scikit-Learn <code>Pipeline</code> with <code>ColumnTransformer</code> to handle scaling (<code>StandardScaler</code>) and encoding (<code>OneHotEncoder</code>) together.</p>
<ul>
  <li><b>Initial Decision Tree:</b> Reached 100% accuracy on the training set but 83.34% on the test set, which showed clear overfitting.</li>
  <li><b>Tuned Decision Tree:</b> Using <code>GridSearchCV</code> (<code>criterion='entropy'</code>, <code>max_depth=10</code>, <code>min_samples_split=20</code>), I pruned the tree to fix the overfitting. This brought the training accuracy to 92.23% and improved the test accuracy to 90.08% (with an ROC-AUC score of 0.93).</li>
</ul>

<h2>Takeaways &amp; Suggestions</h2>
<ul>
  <li>Since weekly sessions strongly drive engagement, introducing weekly login rewards or streak bonuses could help keep players active.</li>
  <li>Almost half of the player base is in the Medium tier; offering small milestone rewards or starter bundles can help convert them into High-engagement players.</li>
  <li>Players with declining session durations can be flagged early using this model for re-engagement notifications.</li>
</ul>

<h2>How to Run</h2>
<ol>
  <li>Install the required libraries: <code>pip install pandas numpy matplotlib seaborn scikit-learn</code></li>
  <li>Open and run <code>Online Gaming Behaviour Project .ipynb</code> in Jupyter Notebook.</li>
</ol>
