# Titanic Survival Prediction

## Project Overview
This project uses Machine Learning to predict whether a passenger survived the Titanic disaster or not.

## Dataset
- Dataset: Titanic dataset from Seaborn
- Total records: 891
- Selected features: Pclass, Sex, Age, Sibsp, Parch, Fare
- Target variable: Survived

## Technologies Used
- Python
- Pandas
- NumPy
- Seaborn
- Matplotlib
- Scikit-learn
- Google Colab

## Machine Learning Model
Logistic Regression

## Project Workflow
1. Load the Titanic dataset.
2. Select important features.
3. Handle missing age values using median.
4. Encode gender into numerical values.
5. Split the dataset into training and testing sets.
6. Train the Logistic Regression model.
7. Evaluate model performance.
8. Make predictions for new passengers.
9. Save and load the trained model.

## Model Evaluation
Evaluation metrics:
- Accuracy
- Confusion Matrix
- Precision
- Recall
- F1-score

## Model File
`titanic_survival_model.pkl`

## Conclusion
The project demonstrates how machine learning can be used to predict passenger survival using passenger information.
