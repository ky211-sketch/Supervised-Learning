# Tecno Customer Churn
### Supervised Machine Learning Challenge- Regression model

## Project Overview :
This project is a Machine Learning application developed to predict customer "Monthly Charges" for a telecom company, using supervised learning model- Regression


## About the Dataset :  

The project uses the Telco Customer Churn dataset containing approximately 7,000 customer records, dowloaded from kaggle : 
     https://www.kaggle.com/datasets/blastchar/telco-customer-churn


## Columns (Features):  
- CustomerID: A unique ID that identifies each customer.
- Gender: Male, Female
- Senior Citizen:  the customer is 65 or older: Yes, No  
- Dependents:  if the customer lives with any dependents: Yes, No. Dependents could be children, parents, grandparents, etc.  
- Tenure (in Months):  the total amount of months that the customer has been with the company by the end of the quarter specified above.  
- Multiple Lines:  the customer subscribes to multiple telephone lines with the company: Yes, No  
- Internet Service: the customer subscribes to Internet service with the company: No, DSL, Fiber Optic, Cable.  
- Contract: current contract type: Month-to-Month, One Year, Two Year. 
- Payment Method: payment method: Bank Withdrawal, Credit Card, Mailed Check  
- Paperless Billing: the customer has chosen paperless billing: Yes, No.  
- Churn:  the status of the customer at the end of the quarter: Churned, stayed.  
- Total Charges: total charges, calculated to the end of the quarter specified above.  

Target Column:    
- Monthly Charge: current total monthly charge for all their services from the company.(continuous value)  

## Data Preprocessing Pipeline:  
- Monthlycharges and Totalcharges are related, so we choose to drop Totalcharges from features columns.  
- Remove `customerID` because it is only an "identifier".  
- Select numerical and categorical features. 
- Use OneHotEncoder() for categorical features.
- use StandardScaler()  for numerical features.  


## Machine Learning Models:  
- 'Random Forest Regressor' as a baseline model  
- Improve random forest model using 'GridSearchCV'
- 'Linear Regression model' train, test then compare.  

The models were evaluated using:  
MAE:  mean absolute error
MSE:  mean squared error
rmse, r_squared  

After comparaison: 
imporved Randomforest is better than previous random forest(errors dicrease, same R_Square)
but linear model still the best model has :the higher r_squared(99.9% of data is trained by the linear model), and the less errors on predicting monthlycharges (error = 1.11$).   

## Save the model  
Using pickle and joblib, the model is saved :  

regression\tecno_customer_regression.pkl
regression\telco_customer_regression.joblib


