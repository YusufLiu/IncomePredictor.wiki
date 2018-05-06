**Solution 1: Linear regression**
Regression models are used to test if a relationship exists between variables; that is, to use one variable to predict another.  However, there is some random error that cannot be predicted. There is a simple formula to represent the basic relationship between the input and output in the linear regression model [2].
The Simple Linear Regression formula: Y = β0+ β1X + error
Where, 
Y = dependent variable (response) 	
X = independent variable (predictor / explanatory)
β0= intercept (value of Y when X = 0)
β1= slope of the regression line  
Error = random error
Sample data or labeled data are used to estimate the true values for the intercept and slope of the formula. Using the sample data, Y = b0 + b1X, and Y = predicted value of Y. The difference between the actual value of Y and the predicted value (using sample data) is known as the error. 
So, Error = (actual value) – (predicted value) 
The first solution has used linear regression to build the machine learning model. The total count of all the available data is 101050. During the data preparation process, the whole dataset has been randomly split with a 70% and 30% ratio, which means that the model is trained on 70% of the available data, and being evaluated on the rest 30%. Training the linear regression model took around 20s and evaluating the model took around 10s. 
The resultant coefficients of the model were: [5134.983665365605, -196738.8587523364,
-5375.06711782812, -4161.871545497067,0.0, -32675.9606318151]   
Intercept: 1153608.7303823817
From the cross-validation result, the percentage that the linear regression model was able to successfully predict the income of a person is 40%. The result means that out of 30000 people there was 15000 people’s income got successfully predicted. In Figure 1, it is clear that the result is better than random because excluding all the outliers, the model was able to successfully predict most of the middle-class people’s income. After analyzing all the important perspectives, the summarized results are shown in Table 1.

![Distribution of prediction ](https://github.com/YusufLiu/IncomePredictor/blob/master/LRResult.png)
