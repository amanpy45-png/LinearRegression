Simple Linear Regression: Placement Predictor
This project demonstrates the implementation of Simple Linear Regression to predict student placement packages based on their CGPA. It includes both a library-based approach using scikit-learn and a custom-built class implementing the mathematical foundations of the algorithm.

🚀 Overview
The goal is to find the "line of best fit" that minimizes the distance between the actual data points and the predicted values. The relationship is defined by the linear equation:
y=mx+c
Where:
y: Predicted Package (Dependent Variable)
x: CGPA (Independent Variable)
m: Slope (Weight)
b: Intercept (Bias)
___________________________________________________________________________________________________________________________________________________________________

🛠️ Features
Data Visualization: Uses Seaborn and Matplotlib to visualize the correlation and the regression line.
Scikit-Learn Implementation: Fast deployment using LinearRegression().
Custom OLS Class (LR1): A "from-scratch" implementation using the mathematical formula:

$$m = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sum (x_i - \bar{x})^2}$$$$b = \bar{y} - m\bar{x}$$
___________________________________________________________________________________________________________________________________________________________________

📂 Project StructureData Loading: Importing placement.csv.
EDA: Initial scatter plot to check for linearity.
Train-Test Split: Dividing data (80/20) to validate model performance.
Modeling:Training via sklearn.
Training via custom LR1 class.
Comparison: Verifying that the custom slope ($m$) and intercept ($b$) match the library results.
Visualization: Plotting the regression line over the training data.
___________________________________________________________________________________________________________________________________________________________________

💻 Technical Stack
Python 3.11
Pandas: Data manipulation.
NumPy: Mathematical operations.
Matplotlib/Seaborn: Data visualization.
Scikit-Learn: Machine learning utilities.
___________________________________________________________________________________________________________________________________________________________________

📈 Output
Predicted placement packages for test data
Calculated slope and intercept for regression line
Visual regression line over scatter plot
___________________________________________________________________________________________________________________________________________________________________

🎯 Learning Outcomes
Understanding Simple Linear Regression mathematically and practically
Difference between library-based and manual implementation
Data visualization for regression analysis
Train-test splitting and model evaluation
Core machine learning workflow for predictive modeling
