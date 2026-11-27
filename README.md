[README.md](https://github.com/user-attachments/files/35524696/README.md)
# LogiCast AI – Logistics Demand Forecasting

**Week 3 – YuvaIntern Internship**

## Project overview
LogiCast AI is a machine-learning project that analyzes historical logistics order records and forecasts daily order demand. The workflow includes daily demand aggregation, exploratory data analysis, time-based feature engineering, model comparison, and a recursive 30-day forecast.

## Files in this repository
- `LogiCast_AI.ipynb` – Google Colab/Jupyter notebook containing the project workflow.
- `requirements.txt` – Python libraries used by the notebook.
- `forecast.csv` – 30-day forecast output supplied from the project run.

## Dataset
The notebook expects a CSV file containing:
- `order_id`
- `order_purchase_timestamp`

Upload your dataset in Google Colab when prompted. The dataset itself is not included in this repository; only share it if its license and privacy terms permit redistribution.

## Methodology
1. Load the order-level CSV dataset.
2. Convert purchase timestamps to datetime and aggregate unique orders by day.
3. Explore daily demand, missing dates, zero-demand days, and unusual spikes.
4. Create calendar features (`Day`, `Month`, `DayOfWeek`, `IsWeekend`) and historical features (`Lag_1`, `Lag_7`, `Lag_14`, `Lag_30`, `Rolling_7`, `Rolling_30`).
5. Split the observations chronologically into training and testing sets.
6. Train Linear Regression, Decision Tree Regressor, and Random Forest Regressor.
7. Compare MAE, MSE, RMSE, and R².
8. Generate a recursive 30-day forecast and export the results.

## Reported project results
The results recorded in the Week 3 project report were:
- Linear Regression: MAE 32.499, MSE 1655.090, RMSE 40.683, R² 0.608
- Random Forest: MAE 31.374, MSE 1819.229, RMSE 42.652, R² 0.570
- Decision Tree: MAE 41.535, MSE 8101.438, RMSE 90.008, R² -0.917

Linear Regression had the lowest RMSE and highest R²; Random Forest had the lowest MAE.

The supplied `forecast.csv` contains the historical simulation forecast for **2018-08-24 to 2018-09-22**: total predicted demand 5,889 orders and average 196.3 orders/day. These are the values provided from the project run, not a live forecast.

## Run in Google Colab
1. Open `LogiCast_AI.ipynb` in Google Colab.
2. Run the cells in order.
3. Upload your dataset when prompted.
4. Check that the column names match the expected dataset fields.
5. Review the generated metrics and forecast.

## Author
**Parth Godage**  
YuvaIntern – Logistics Data Science Analyst Intern  
Week 3 Internship Task
