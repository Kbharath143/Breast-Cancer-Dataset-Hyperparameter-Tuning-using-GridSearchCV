# Breast-Cancer-Dataset-Hyperparameter-Tuning-using-GridSearchCV
Hyperparameter Tuning using GridSearchCV

##  Objective
To improve machine learning model performance by tuning hyperparameters using GridSearchCV on the Breast Cancer dataset.
##  Dataset
•	Built-in dataset from sklearn
•	Name: Breast Cancer Dataset
•	Type: Classification
•	Target Classes:
              0 → Malignant
              1 → Benign
##  Technologies Used
•	Python
•	Pandas
•	NumPy
•	Scikit-learn
##  Steps Involved
### 1. Import Libraries
Imported required ML and evaluation libraries.
### 2. Load Dataset
Loaded dataset using `load_breast_cancer()`.
### 3. Data Splitting
Split data into:
•	80% Training
•	20% Testing
### 4. Train Default Model
Used Support Vector Machine (SVM) without tuning.
### 5. Define Parameter Grid
Parameters tuned:
•	C
•	kernel
•	gamma
### 6. Apply GridSearchCV
Performed 5-fold cross-validation to test parameter combinations.
### 7. Get Best Parameters
Identified best hyperparameters.
### 8. Evaluate Tuned Model
Compared tuned accuracy with default accuracy.
##  Hyperparameters Tuned
| Parameter | Values Tested |
| C         | 0.1, 1, 10    |
| Kernel    | linear, rbf   |
| Gamma     | scale, auto   |
##  Results
•	Default model accuracy obtained.
•	Tuned model showed improved performance.
•	GridSearchCV selected optimal parameters automatically.
##  Conclusion
Hyperparameter tuning significantly improves model accuracy.  
GridSearchCV helps find the best parameter combination using cross-validation, reducing overfitting and improving generalization.

