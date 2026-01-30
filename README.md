Group Members:
# Mohith Paramesha, 
# Anish Gaware, 
# Keyur Choudhary, 
# Atharv Sawant


We have chosen the Heart Disease Dataset for Data Preprocessing, it includes clinical and demographic information of patients and also includes both numerical and categorical attributes.
HANDLING MISSING VALUES
Convert target to 0 and 1 as the final result is No Cancer or Cancer
Scaling Numerical Features
Z-score Standardization
Mean is 0, Standard Deviation is 1
Works fine with normally distributed Data

Min-Max Normalization
Scales data between 0 and 1
Sensitive to outliers

HANDLING NOISE
We are selecting the Serum Cholesterol feature, which is 'chol' in the dataset

Outliers were detected using the Z-score method with a threshold of 3.
Outliers were removed to reduce their influence on model performance, as extreme values can distort machine learning algorithms.

The correlation-based filter method was used because it is simple, computationally efficient, and suitable for small datasets. 
It helps identify features that have the strongest relationship with the target variable.

The wrapper method (RFE) was applied to select the most important features for heart disease prediction. 
The selected features included age, chest pain type, maximum heart rate, oldpeak, and number of major vessels.
