🧠 Methodology and Logic

This project uses basic Decision Tree concepts based on Entropy and Information Gain to predict whether a customer will default on a loan based on their annual income.

First, the system reads the dataset (loan.csv) and calculates the entropy of the entire dataset, which measures the level of uncertainty in the target variable (Default: Yes/No). Entropy helps in understanding how mixed the classes are in the data.

Next, the algorithm tries multiple possible income split points. These split points are calculated from the unique income values in the dataset. For each possible split, the data is divided into two groups:

Customers with income less than or equal to the threshold

Customers with income greater than the threshold

For each split, the weighted entropy of the two groups is calculated. Using this, the information gain is computed as:

Information Gain = Base Entropy − Weighted Entropy after Split

The split that gives the maximum information gain is selected as the best threshold, because it reduces uncertainty the most and separates the data more effectively.
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/53f4e6d5-eab3-412e-90a9-0ff40df19509" />


📌 Prediction Rule

After finding the best threshold, the system uses a simple rule for prediction:

If Income ≤ Threshold → Yes (Will Default)

Else → No (Will Not Default)

This rule is then used in the Flask web application to predict the loan default status for any user-entered income value.

🎯 Purpose of This Approach

Demonstrates how entropy and information gain are used in decision trees

Shows how a best split is selected from data

Provides a simple and clear machine learning decision rule

Integrates ML logic with a Flask web interface for real-time prediction