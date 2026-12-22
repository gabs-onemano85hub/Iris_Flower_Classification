Iris Flower Classification Model 
Project Overview
This project focuses on building a Machine Learning classification model that predicts the species of an Iris flower based on four physical measurements: sepal length, sepal width, petal length and petal width.
The project uses the Iris dataset provided by Scikit-learn and compares three classification algorithms to identify the best-performing model.
The project was completed as part of the Inter Net Internship Programme – AI/ML Development Track (Task 2).
Project Objectives
•	Load and explore the Iris flower dataset.
•	Examine class distribution and relationships between flower measurements.
•	Perform data splitting and feature scaling.
•	Train and compare three classification algorithms.
•	Evaluate model performance using appropriate classification metrics.
•	Apply 5-fold cross-validation.
•	Perform hyperparameter tuning using GridSearchCV.
•	Save the trained model.
•	Develop a prediction function that returns the predicted species and confidence score.
Dataset Description
The Iris dataset contains 150 flower samples belonging to three species:
1.	Setosa
2.	Versicolor
3.	Virginica
Each sample contains four numerical features:
Feature	Description
Sepal length	     Length of the sepal in cm
Sepal width	    Width of the sepal in cm
Petal length	     Length of the petal in cm
Petal width	     Width of the petal in cm
Each species contains 50 samples, making the dataset balanced.
Tools and Technologies
•	Python
•	Pandas
•	NumPy
•	Scikit-learn
•	Matplotlib
•	Seaborn
•	Jupyter Notebook
•	Joblib
•	Git and GitHub
Project Workflow
1. Data Loading and Inspection
Loaded the Iris dataset using Scikit-learn and converted it into a Pandas DataFrame.
Performed:
•	Dataset inspection.
•	Data type examination.
•	Descriptive statistical analysis.
•	Missing value checks.
•	Species distribution analysis.
The dataset contained 150 observations, four numerical features and one target variable. No missing values were detected.
2. Exploratory Data Analysis (EDA)
Generated visualizations to understand the distribution and relationships between the flower measurements.
Visualizations included:
•	Iris flower pair plot.
•	Species distribution chart.
The pair plot revealed that petal length and petal width are particularly useful for distinguishing the three species.
3. Data Preprocessing
Separated the independent variables (features) from the dependent variable (target).
Applied stratified train-test splitting:
•	Training dataset: 120 samples (80%).
•	Testing dataset: 30 samples (20%).
Used StandardScaler to normalize numerical features for algorithms that require feature scaling, particularly KNN and SVM.
4. Model Development
Trained and compared three classification algorithms:
K-Nearest Neighbours (KNN)
Used neighbouring data points to classify flower species.
Decision Tree Classifier
Used decision-based rules to classify flowers based on their measurements.
Support Vector Machine (SVM)
Used a support vector approach to identify decision boundaries between flower species.
5. Model Evaluation
Evaluated the three models using:
•	Accuracy
•	Precision
•	Recall
•	F1-score
•	Confusion Matrix
Model Performance Comparison
Model	Accuracy	Precision	Recall	F1-Score
KNN	93.33%	94.44%	93.33%	93.27%
Decision Tree	93.33%	93.33%	93.33%	93.33%
SVM	96.67%	96.97%	96.67%	96.66%
The original SVM model achieved the highest test accuracy of 96.67%.
6. Cross-Validation
Applied 5-fold cross-validation to examine model performance across different training and validation subsets.
Model	Mean Cross-Validation Accuracy
KNN	96.67%
Decision Tree	94.17%
SVM	96.67%
The cross-validation results showed that KNN and SVM achieved the highest mean validation accuracy.
7. Hyperparameter Tuning
Applied GridSearchCV to optimize the SVM classifier.
The search evaluated 32 parameter combinations using 5-fold cross-validation, resulting in 160 model fits.
Best parameters identified:
•	C: 0.1
•	Gamma: scale
•	Kernel: linear
Best cross-validation accuracy: 97.50%
The tuned SVM achieved 93.33% accuracy on the held-out test dataset. Although its cross-validation score was higher, its test performance was lower than the original SVM model.
8. Final Model Selection
The original RBF-based SVM was selected as the final model because it achieved 96.67% test accuracy and performed consistently well during cross-validation.
The model was trained and saved using Joblib.
Saved model file:
iris_flower_classifier.joblib
9. Prediction Function
Developed a Python function that accepts four flower measurements and returns:
•	Predicted Iris flower species.
•	Prediction confidence percentage.
Example input:
predict_iris_flower(
    5.1,
    3.5,
    1.4,
    0.2
)
Example result:
Predicted Iris Species: setosa
Prediction Confidence: 97.21%
Project Files
Iris-Flower-Classification/
│
├── Iris_Flower_Classification.ipynb
├── iris_flower_classifier.joblib
├── iris_pairplot.png
├── iris_confusion_matrix.png
└── README.md
Key Findings
•	The dataset was balanced, with 50 samples per species.
•	Petal measurements provided strong discriminatory information.
•	All three classifiers achieved good classification performance.
•	The original SVM achieved the highest test accuracy of 96.67%.
•	Hyperparameter tuning improved the cross-validation score, but did not improve held-out test accuracy.
Conclusion
This project demonstrates the application of supervised Machine Learning techniques to a multi-class classification problem.
By exploring the dataset, preprocessing features, training multiple classifiers, evaluating performance and applying hyperparameter tuning, the project identified the original RBF-based Support Vector Machine as the best-performing final model on the test dataset.
The project also provided practical experience in model evaluation, cross-validation, model persistence and developing prediction functions.
Author
Gabriel Juwon Onemano
Data Science Learner | Machine Learning Enthusiast

________________________________________
Project completed as part of the Inter Net Internship Programme – AI/ML Development Track.


