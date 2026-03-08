# Loan Approval Prediction using Machine Learning
## Project Description

This project focuses on predicting whether a loan application will be approved based on applicant information such as income, education, credit history, and property area. Financial institutions use similar predictive models to evaluate loan applications and reduce the risk of default.
The project demonstrates the complete machine learning workflow including data exploration, preprocessing, model training, and evaluation using different classification algorithms.
Python libraries such as Pandas, NumPy, Matplotlib, Seaborn, and scikit-learn are used throughout the project.

## Objectives

### The main objectives of this project are:

* To analyze loan applicant data
* To perform data preprocessing and handle missing values
* To convert categorical data into numerical form
* To train multiple machine learning classification models
* To compare model performance using accuracy score
* To determine the most effective algorithm for loan approval prediction

## Dataset Information
The dataset contains 13 features describing different characteristics of loan applicants.

## Feature	Description

* Loan_ID:	Unique ID assigned to each loan application
* Gender:	Gender of the applicant
* Married:	Marital status of the applicant
* Dependents:	Number of dependents
* Education:	Whether the applicant is a graduate
* Self_Employed:	Indicates if the applicant is self-employed
* ApplicantIncome:	Income of the main applicant
* CoapplicantIncome:	Income of the co-applicant
* LoanAmount:	Loan amount requested
* Loan_Amount_Term:	Loan repayment period (months)
* Credit_History:	Past credit repayment history
* Property_Area:	Area type (Urban / Rural / Semi-Urban)
* Loan_Status:	Target variable (Y = Approved, N = Not Approved)

## Machine Learning Models Used

The following classification models were implemented and compared:

* K-Nearest Neighbors
* Random Forest
* Support Vector Machine
* Logistic Regression

These models were trained using the scikit-learn machine learning library.

## Project Workflow

The project follows these steps:

* 1 Data Loading

The dataset is imported using Pandas and inspected to understand its structure, data types, and number of records.

* 2 Data Cleaning

Missing values are identified and handled appropriately to ensure the dataset is suitable for training machine learning models.

* 3 Exploratory Data Analysis

Visualizations are created using Matplotlib and Seaborn to understand relationships between variables and identify patterns.

* 4 Data Encoding

Categorical variables such as Gender, Married, and Property Area are converted into numerical format using label encoding.

* 5 Feature Selection

The target variable Loan_Status is separated from the feature variables.

X = data.drop("Loan_Status", axis=1)
y = data["Loan_Status"]

* 6 Train-Test Split

The dataset is divided into training and testing sets using the train_test_split() function.

Training Data: 60%

Testing Data: 40%

* 7 Model Training

Multiple classification algorithms are trained using the training dataset.

* 8 Model Evaluation

The models are evaluated using accuracy score to measure their prediction performance.

### Model Performance

Model	Accuracy
* K-Nearest Neighbors	75.41%
* Random Forest	98.32%
* Support Vector Machine	68.43%
* Logistic Regression	81.28%

Among all the models, Random Forest achieved the highest accuracy on the test dataset in initial state.

## Project Screenshots

![Dataset Overview](Images/1.png)

![Dataset Overview](Images/2.png)

![Dataset Overview](Images/3.png)

![Dataset Overview](Images/4.png)

![Dataset Overview](Images/5.png)

![Dataset Overview](Images/6.png)

![Dataset Overview](Images/7.png)

![Dataset Overview](Images/8.png)

### Tools and Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

### Conclusion

This project demonstrates how machine learning algorithms can be applied to predict loan approval based on applicant details. By comparing multiple models, the Random Forest algorithm provided the highest accuracy for this dataset.
The project highlights the importance of data preprocessing, proper model selection, and evaluation techniques in building effective predictive models.

