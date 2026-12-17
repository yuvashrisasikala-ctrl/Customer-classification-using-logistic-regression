 # Customer Classification Using Logistic Regression

## About the Project

Customer Classification is a Machine Learning project that predicts whether a customer will leave a service or continue using it. This project uses the **Telco Customer Churn Dataset** and the **Logistic Regression** algorithm to classify customers based on their service information, tenure, monthly charges, and other details.

## Objectives

- To understand the concept of Logistic Regression.
- To analyze customer information and service details.
- To preprocess categorical data.
- To build a Machine Learning classification model.
- To predict customer churn.
- To evaluate the model using accuracy.

## Dataset Description

- **Dataset Name:** Telco Customer Churn Dataset
- **Dataset Source:** Kaggle
- **Dataset Link:** https://www.kaggle.com/datasets/blastchar/telco-customer-churn
- **Total Records:** 7,043
- **Total Columns:** 21

The dataset contains customer information such as tenure, monthly charges, total charges, contract type, internet service, and churn status.

## Selected Features

| Feature | Description |
|---|---|
| Tenure | Number of months the customer has stayed |
| MonthlyCharges | Monthly amount charged to the customer |
| TotalCharges | Total amount charged to the customer |
| SeniorCitizen | Indicates whether the customer is a senior citizen |
| Contract | Type of customer contract |
| InternetService | Type of internet service |
| Churn | Target variable indicating customer churn |

### Target Variable

- **0 – No:** Customer stayed.
- **1 – Yes:** Customer left.

## Software Requirements

- Python
- VS Code
- Pandas
- Matplotlib
- Scikit-learn

## Algorithm Used

### Logistic Regression

Logistic Regression is a supervised Machine Learning algorithm used for classification problems. It predicts the probability of an outcome belonging to a particular class.

In this project, Logistic Regression is used to classify customers into two categories:

- **Churn:** Customers who left the service.
- **No Churn:** Customers who continued using the service.

## Methodology

1. Import the required Python libraries.
2. Load the Telco Customer Churn dataset.
3. Display the first five rows of the dataset.
4. Explore the dataset information and structure.
5. Check for missing values.
6. Convert TotalCharges into numerical format.
7. Preprocess and encode categorical data.
8. Select independent and dependent variables.
9. Split the dataset into training and testing sets.
10. Apply feature scaling.
11. Train the Logistic Regression model.
12. Predict customer churn.
13. Calculate model accuracy.
14. Visualize actual and predicted values.

## Implementation

### 1. Data Loading
The Telco Customer Churn dataset is loaded using the Pandas library.

### 2. Data Exploration
The dataset is explored using functions such as `head()`, `info()`, `shape`, and `isnull().sum()`.

### 3. Data Preprocessing
The TotalCharges column is converted into numerical format. Missing values are handled before model training.

### 4. Categorical Data Encoding
Categorical values are converted into numerical values using Label Encoding.

### 5. Feature Selection

The following independent features are selected:

- Tenure
- MonthlyCharges
- TotalCharges
- SeniorCitizen
- Contract
- InternetService

**Target Variable:** Churn

### 6. Train-Test Splitting
The dataset is divided into training and testing sets to train and evaluate the model.

### 7. Feature Scaling
StandardScaler is used to standardize the input features.

### 8. Model Training
The Logistic Regression algorithm is trained using the training dataset.

### 9. Prediction
The trained model predicts whether customers will leave the service or continue using it.

### 10. Model Evaluation
The model performance is evaluated using Accuracy Score.

## Data Visualization

The following charts are used in this project:

### 1. Customer Churn Distribution
Displays the number of customers who stayed and left the service using a bar chart.

### 2. Actual vs Predicted Churn
Uses a scatter plot to compare actual and predicted customer churn values.

## Evaluation Metric

### Accuracy Score

Accuracy measures the percentage of correctly predicted customer classifications out of all predictions.

**Model Accuracy: Approximately 79.27%**

The model achieved approximately 79.27% accuracy using the selected features and train-test split.

## Expected Outcome

The project predicts whether a customer will leave the service or continue using it. It demonstrates the application of Logistic Regression for customer classification and evaluates the model using accuracy.

## Future Enhancements

- Improve model performance using additional relevant features.
- Experiment with other classification algorithms.
- Analyze customer churn patterns in greater detail.
- Develop an interactive customer churn prediction application.

## Technologies Used

- Python
- VS Code
- Pandas
- Matplotlib
- Scikit-learn
- Machine Learning

## Conclusion

This project provides a basic understanding of Machine Learning classification using Logistic Regression. It demonstrates the complete process of data loading, preprocessing, feature selection, categorical encoding, model training, prediction, evaluation, and visualization using Python.

