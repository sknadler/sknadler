# 👋🏻 Hi! I'm Samantha Nadler!
### 👩🏻‍💻 B.S. Computer Science and Mathematics '27 | M.S. Data Science '28 at Hofstra University <br> 🏟️ Aspiring Sports Data Scientist

Welcome to my portfolio! I build statistical models, machine learning pipelines, and data visualizations to solve complex, real-world problems with a focus in both sports analytics and biostatistics.

I've been interested in data science since my senior year of high school, after I declared a double major in computer science and mathematics. I'm always teaching myself new skills in data science to build on my foundational knowledge from the [Break Through Tech AI Program](https://www.breakthroughtech.org/), which I participated in during the 2024-2025 school year.

## 🛠️ Skill Set
- **Languages:** Python, R, SQL | Java, JavaScript, HTML/CSS | English (***native***), Spanish (***working proficiency***)
- **Libraries:** NumPy, Pandas, Matplotlib, Seaborn, Statsmodels, SciPy, Scikit-learn, TensorFlow | tidyverse, shiny
- **Tools & Technologies:**  Git/GitHub, Jupyter Notebook, RStudio, Microsoft Office, Visual Studio Code, Power BI
- **Relevant Coursework:** Probability and Statistics I/II, Applied Statistical Methods, Advanced Probability and Statistics, Statistical Learning, Machine Learning, Foundations of Data Science, Neural Networks, Linear Algebra

## Project Highlights

### 🧢 [Modeling MLB Pitcher Stamina using Game-Level Stuff Data](https://github.com/sknadler/mlb-pitcher-stamina)
**Tech Stack:** Python (`NumPy`, `Pandas`, `Matplotlib`, `PyBaseball`, `Scikit-learn`) | Jupyter Notebook

A decades-long trend for MLB pitchers is that they are averaging fewer pitches and innings per game started. In a sport where pitchers were celebrated for pitching a complete nine-inning game, a steady decline in innings pitched has left starting pitchers averaging around 5.0 innings pitched per game started in 2024, which has dropped an inning from eight years prior. This project considers in-game averages, ranges and decays of pitch mix, pitch speed, spin rate and pitch break from each pitch type used in a game fit on a 10-fold LASSO regression cross-validation to model the log transform pitches thrown, achieving an $R^2$ of .768 and an RMSE of .1395. The top 15 and bottom 15 coefficients from the LASSO model provide clear evidence that in order to maximize the number of pitches thrown, part of the optimal solution is that a pitcher should maximize batters faced while maintaining a consistent release speed.

### ⚾ [Does the Home Run Derby Affect a Batter's Swing?](https://github.com/sknadler/hrd-analysis)
**Tech Stack:** Python (`NumPy`, `Pandas`, `Matplotlib`, `SciPy`, `PyBaseball`) | Jupyter Notebook

There has been plenty of discourse among baseball writers whether or not participating in the Home Run Derby harms a batter's swing, with many recent arguments against the existence of a "Home Run Derby curse." This project analyzes the batting performances of the eight participants of the 2024 Home Run Derby between season halves by creating a novel Statcast-like metric, the Post-Break Performance Index (PBPI), utilizing weighted versions of Batting Average (BA), Slugging Percentage (SLG), and Isolated Power (ISO) to determine positive or negative changes in each batter's offensive production as the season progressed, and visualizing trends in each batter's at-bat outcomes, plate discipline, and swing kinematics.

### 🏥 [Identifying Patient Features Predictive of Emergency Department Use](https://github.com/sknadler/math-138-harmony-healthcare/tree/main/Feature_Selection)
**Tech Stack:** R (`tidyverse`, `glmnet`) | RStudio, R Markdown

As my final project for MATH 138 (Mathematical Probability and Statistics II) in the spring 2025 semester, I served as a statistical consultant for [Harmony Healthcare Long Island](https://www.harmonyhealthcareli.org/), a Long Island-based healthcare provider serving underprivileged communities, with the goal of identifying patient features which would be predictive of whether a patient would use the emergency room. This information is useful for helping to direct patients to earlier interventions with better outcomes and at a lower cost than using the emergency department. My class of eight students worked together on this project in three teams: data cleaning and visualization, feature selection, and validation. My team was responsible for taking a cleaned version of the raw data and using LASSO regression to determine which factors were most determinant of a patient's decision to be readmitted to the emergency department, then when sent to the validation team, measured a .695 AUC metric on just the selected features.

## All Projects
***All repositories include well-documented notebooks to ensure full reproducibility of results.***

### 🐍 Python Projects
- [Modeling MLB Pitcher Stamina using Game-Level Stuff Data](https://github.com/sknadler/mlb-pitcher-stamina)
- [Multilabel Classification for Movie Genres](https://github.com/sknadler/movie-classification)
- [Does the Home Run Derby Affect a Batter's Swing?](https://github.com/sknadler/hrd-analysis)
- [Analyzing Player Performance of MLB Silver Slugger Award Finalists](https://github.com/sknadler/batting-trends-in-silver-sluggers)
- [Predicting Auto Claims Severity](https://github.com/Allstate1A-BTT/Allstate1A-Studio-Project) (***with Allstate***)
- [Understanding U.S. Wage Gaps with Python Machine Learning Models](https://github.com/sknadler/income-prediction)
- [Model Selection for Logistic Regression: Airbnb Superhost Classification](https://github.com/sknadler/airbnb-superhost-classification)

### ®️ R Projects
- A Look at In-Season Trends for Fielding Independent Pitching (***in-progress***)
- [Identifying Patient Features Predictive of Emergency Department Use](https://github.com/sknadler/math-138-harmony-healthcare) (***with Harmony Healthcare Long Island***)
- [Understanding Perception of VR Technology in the Classroom](https://github.com/sknadler/vr-usage-in-education)

### 🖥️ Select Research Projects
- Multireader Multicase Statistical Analysis for Binary Outcome Observer Studies on Correlated Images in MRI (***Hofstra MoMI***)
- Non-Target Analysis for the Identification of Photochemical Degradation Products (***Hofstra IURC***)
- Critical Vulnerabilities in Machine Learning Classifiers Susceptible to Adversarial Doppelganger Attacks (***Hofstra ASPiRe***)

## Contact Me!
- 📧 Email: [nadler.2004@gmail.com](mailto:nadler.2004@gmail.com)
- 🔗 LinkedIn: [linkedin.com/in/sknadler](https://www.linkedin.com/in/sknadler)
- 📄 Check out my resume [here](https://drive.google.com/file/d/1iCaHxMNmdGydrlP008TWUm9bK22TYwAH/view?usp=sharing)!

<!---
samanthanadler/samanthanadler is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
