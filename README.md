# What Drives the Price of a Car?

Analyze what drives used car prices and build predictive models using the vehicles.csv dataset. This repo includes a clean, organized notebook covering CRISP-DM phases, EDA, data cleaning, feature engineering, modeling with cross-validation and clear business-focused findings.

• Main notebook: prompt_II.ipynb  
• Data: vehicles.csv  
• Outputs: output/

## How to Run

1. Open prompt_II.ipynb in VS Code or Jupyter.
2. Ensure Python 3.9+ is available. Install required packages if prompted: pandas, numpy, seaborn, matplotlib, scikit-learn, scipy.
3. Run cells top-to-bottom. Plots and evaluation tables will render inline. A Findings & Recommendations section is generated near the end.


## Business Understanding

Client: Used car dealership aiming to understand key drivers of resale price and to improve acquisition and pricing decisions.  
Problem framing: Supervised regression to predict price from structured attributes (year, odometer, condition, manufacturer, model, fuel, transmission, type, etc.).

## Evaluation Metric

Primary: RMSE (dollars) — penalizes larger errors more heavily, aligned with price accuracy.  
Secondary: MAE (robust to outliers) and R² (explained variance). The notebook reports all three on cross-validation and test set.

## Findings (Summary)

High-level drivers observed:

- Age (newer vehicles command higher prices)
- Mileage/odometer (lower mileage → higher price)
- Manufacturer/model (brand/model premiums)
- Condition and features (e.g., automatic transmission, verified VIN)

Actionable recommendations:

1. Prioritize late-model, low-mileage inventory.
2. Highlight condition, service history, and VIN verification in listings.
3. Focus on brands/models with strong value retention; use model outputs to guide acquisition.
4. Consider reconditioning/certification to increase realized price on higher-mileage units.

Next steps:

- Add prediction intervals/uncertainty (quantile regression or conformal).
- Expand feature set (e.g., trim/options) if available.
- Periodically retrain models with recent sales data.

## Notes
