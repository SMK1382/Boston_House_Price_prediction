Project: Boston Housing Price Prediction using Linear Regression
---------------------------------------------------------------

📘 Overview:
This project aims to predict house prices in the Boston area using a simple Linear Regression model.  
Instead of using all available features from the original Boston Housing dataset,  
only three key features were selected to keep the model simple and interpretable:

- MEDINC  → Median income of residents in the area  
- AVEROOMS → Average number of rooms per dwelling  
- HOUSAGE  → Average house age  

A bias (intercept) term is also included in the model.

---------------------------------------------------------------

📊 Dataset:
The dataset contains information about housing conditions and socio-economic factors in Boston neighborhoods.  
In this simplified version, we only use three numerical features and one target variable:

- **Input features:** MEDINC, AVEROOMS, HOUSAGE  
- **Target variable:** PRICE (median house price)

---------------------------------------------------------------

⚙️ Project Steps:

1. **Data Loading**
   The data is imported using Python (e.g., from a CSV file or sklearn dataset).

2. **Feature Selection**
   Only the following columns are selected:
   ```python
   X = data[['MEDINC', 'AVEROOMS', 'HOUSAGE']]
   y = data['PRICE']

