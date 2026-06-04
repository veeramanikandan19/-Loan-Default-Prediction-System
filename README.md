# -📊 Loan Risk Analysis and Loan Amount Prediction
📌 Project Overview

This project analyzes loan data to identify risk categories, understand borrower behavior, and predict loan amounts using Machine Learning. The project performs data cleaning, exploratory data analysis (EDA), risk assessment, visualization, and predictive modeling using Python.

The goal is to gain insights into factors affecting loan repayment and loan approval amounts.
🎯 Objectives
The main objective is to perform EDA, build a Linear Regression model, and create an interactive dashboard to understand patterns and support decision-making.
This project aims to:
1. Data Collection
• Load loan dataset from Kaggle
• Understand dataset structure and features
2. Data Cleaning & Preprocessing
• Check missing values
• Handle null values in income and employment
• Convert categorical variables (term, home ownership, purpose)
• Ensure correct data types
3. Descriptive Statistics
• Calculate:
o Average loan amount
o Average income
o Interest rate distribution
• Understand spread and variation
4. Default Behavior Analysis
• Compare:
•	Fully Paid vs Default loans
• Identify high-risk borrower groups 
5. Group-Based Analysis
• Income vs default
• Employment length vs default
• Loan purpose vs default
• Home ownership vs default
6. Relationship Analysis
• Loan amount vs default
• Interest rate vs default
• Income vs loan amount
• Identify strong influencing factors
7. Data Visualization
• Bar charts → Default distribution
• Histograms → Income & loan distribution
• Scatter plots → Relationships
• Box plots → Outlier detection
• Heatmaps → Correlation
8. Risk Analysis
• Classify borrowers into:
•	Low Risk 
•	Medium Risk 
•	High Risk 
• Identify potential defaulters
9. Predictive Modeling (Linear Regression)
• Define variables:
•	Independent variables: annual_inc, int_rate, term 
•	Dependent variable: loan_amnt 
• Split data into training and testing sets
• Build Linear Regression model
• Train the model
• Predict loan amount
10. Model Evaluation
• Calculate R² Score
• Analyze residuals
• Evaluate prediction accuracy
11. Dashboard Creation
• Create interactive dashboard using Plotly
• Include visualizations:
•	Income vs Loan Amount 
•	Loan distribution 
•	Default comparison 
•	Interest rate trends 
• Add interactive features:
•	Filters (loan term, purpose) 
•	Dynamic charts 
12. Insights & Conclusion
• Identify key default factors
• Understand borrower financial behavior
• Support better loan approval strategies

#-Dataset Source: Kaggle
Dataset Link:

https://www.kaggle.com/datasets/wordsforthewise/lending-club

Dataset Name: Lending Club Loan Data

⚙️ Project Workflow
1. Data Loading
Embedded CSV dataset is loaded into a Pandas DataFrame.
2. Data Cleaning
Removed % symbol from interest rates.
Converted interest rates to numeric values.
Extracted numeric values from loan term and employment length.
Handled missing values.
3. Data Preprocessing
Converted loan status into numerical values:
Fully Paid → 0
Charged Off → 1
Encoded categorical features using Label Encoding.
4. Exploratory Data Analysis (EDA)

Generated:

Loan Status Distribution
Annual Income Distribution
Loan Amount Distribution
Income vs Loan Amount Analysis
Interest Rate vs Loan Status
Correlation Heatmap
5. Risk Analysis

Loans were categorized as:

Interest Rate	Risk Category
< 10%	Low Risk
10% - 18%	Medium Risk
≥ 18%	High Risk
6. Machine Learning Model

Implemented a Linear Regression Model using:

Input Features

Annual Income
Interest Rate
Loan Term

Target Variable

Loan Amount
7. Model Evaluation

Performance metrics:

R² Score
Mean Absolute Error (MAE)
8. Interactive Visualizations

Created interactive dashboards using Plotly:

Loan Amount Distribution
Income vs Loan Amount
Interest Rate vs Loan Status
Loan Purpose vs Risk Category
📈 Key Insights
Higher interest rates are associated with higher loan default risk.
Annual income influences the loan amount approved.
Employment length can impact repayment behavior.
Risk categorization helps identify potential defaulters.
Data visualization provides clear insights into borrower trends.
🚀 How to Run the Project
Clone the Repository
git clone https://github.com/your-username/loan-risk-analysis.git
cd loan-risk-analysis
Install Required Libraries
pip install pandas numpy matplotlib seaborn plotly scikit-learn
Run the Program
python loan_risk_analysis.py

Or open the notebook in Google Colab and run all cells.

📷 Output

The project generates:
<img width="599" height="430" alt="image" src="https://github.com/user-attachments/assets/930c072e-0472-4ed5-a838-a5502c014bb6" />
<img width="694" height="435" alt="image" src="https://github.com/user-attachments/assets/1579ad6d-f545-4590-a21c-7c3a84db42b4" />
<img width="698" height="444" alt="image" src="https://github.com/user-attachments/assets/0dc25c6f-6159-4cb7-9f26-6abca67b724f" />
<img width="719" height="448" alt="image" src="https://github.com/user-attachments/assets/51d13e62-b900-4068-b96f-7f9f2d7a389d" />
<img width="688" height="448" alt="image" src="https://github.com/user-attachments/assets/a7748515-7310-4aca-a130-175beff32068" />
<img width="914" height="462" alt="image" src="https://github.com/user-attachments/assets/9d51f47d-544f-4c87-aa43-9006b8738e05" />
<img width="1213" height="460" alt="image" src="https://github.com/user-attachments/assets/e037ae7b-83b4-413e-931a-7e37909d7c6b" />
<img width="1194" height="475" alt="image" src="https://github.com/user-attachments/assets/a24dceea-11b9-49a6-b25b-524bd4f6fb9c" />
<img width="1197" height="486" alt="image" src="https://github.com/user-attachments/assets/5749a562-6c63-4119-8d0d-7570bca9bb0f" />
<img width="1215" height="539" alt="image" src="https://github.com/user-attachments/assets/3bd0aa02-b473-4a4a-82c5-56b30931aa1f" />

Project Completed Successfully
Insights:
1. High interest rates indicate higher default risk
2. Income influences loan amount approval
3. Employment length affects repayment behavior
4. Risk categories help identify potential defaulters

👨‍💻 Author
Veeramanikandan.S

Student Project – Loan Risk Analysis and Loan Amount Prediction using Python and Machine Learning.
