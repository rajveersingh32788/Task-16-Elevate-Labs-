📌 Project Objective

The objective of this task was to perform time-series forecasting to analyze sales trends and predict future sales using Python.

Forecasting is widely used in business planning for:

Inventory management

Revenue prediction

Budget allocation

Strategic decision making

🗂 Dataset Description

The dataset used was the BigMart Sales Dataset.

Key Columns:

Item Identifier

Item Type

Item MRP

Outlet Identifier

Outlet Establishment Year

Item Outlet Sales

⚠️ Important:
The dataset did not contain a time-based sales date column. Therefore, Outlet_Establishment_Year was used to simulate time-series behavior by aggregating total yearly sales.

🛠 Tools & Libraries Used

Python (Google Colab)

pandas

numpy

matplotlib

statsmodels

scikit-learn

🔄 Steps Performed
1️⃣ Data Loading

Imported dataset using pandas.

Checked structure and column names.

2️⃣ Data Aggregation

Grouped data by Outlet_Establishment_Year.

Calculated total yearly sales using:

groupby('Outlet_Establishment_Year')['Item_Outlet_Sales'].sum()
3️⃣ Time-Series Preparation

Converted year column to datetime format.

Sorted index chronologically.

Assigned yearly frequency.

Handled missing years using forward fill (ffill()).

This ensured:

Proper time-based forecasting

No warnings

No missing values

4️⃣ Trend Visualization

Plotted yearly sales trend.

Observed fluctuations and overall trend behavior.

5️⃣ Train-Test Split

Used 80% training data.

Used 20% testing data.

Split was time-based to avoid data leakage.

6️⃣ Forecasting Model

Model Used:
Exponential Smoothing (Holt’s Linear Trend Method)

Reason:

Suitable for trend-based data.

Works well with non-seasonal yearly data.

To avoid convergence warnings due to limited data points, manual smoothing parameters were used.

7️⃣ Model Evaluation

Two evaluation metrics were calculated:

🔹 MAE (Mean Absolute Error)

Measures average absolute difference between actual and predicted values.

🔹 MAPE (Mean Absolute Percentage Error)

Measures percentage error between actual and predicted values.

Special handling was applied to avoid:

Division by zero

NaN errors

8️⃣ Future Forecast

The model predicted sales for the next 3 years based on historical trend patterns.

The forecast showed a gradual upward trend, indicating potential business growth if current patterns continue.

📉 Challenges Faced & Debugging

During implementation, the following issues were encountered and resolved:

Frequency warning due to missing time index frequency.

Convergence warning due to small dataset.

NaN errors caused by missing years after frequency assignment.

MAPE returning NaN due to division by zero.

All issues were resolved through:

Assigning proper yearly frequency.

Filling missing values.

Using manual smoothing parameters.

Applying safe MAPE calculation.

📊 Business Interpretation

Forecasting helps businesses:

Plan future inventory

Predict revenue growth

Improve financial planning

Support expansion decisions

Although the dataset lacked a proper sales date column, the project successfully demonstrates a structured time-series forecasting workflow.
