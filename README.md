# COM7303 Project

## Design and Evaluation of a Machine Learning-Based Predictive Auto-Scaling Prototype Using Public Cloud Workload Traces

The project investigates whether short-term workload forecasting can support predictive auto-scaling decisions when compared with fixed and reactive scaling strategies. The implementation uses the public Azure Functions workload trace and evaluates both forecasting accuracy and simulated resource-allocation outcomes.

## Repository Contents

- `COM_7303_Project.ipynb` – Google Colab notebook containing the complete implementation.
- `README.md` – Project and reproducibility information.

## Dataset

The project uses the public **Azure Functions Dataset 2019**.

The raw dataset is not included in this repository because it is publicly available from the original source:

https://github.com/Azure/AzurePublicDataset/blob/master/AzureFunctionsDataset2019.md

The main file used in the implementation is:

`invocations_per_function_md.feather`

The complete invocation dataset contains 618,545 function-day records and 1,445 columns. It is aggregated into a platform-level minute-by-minute workload series before forecasting.

## Implementation

The notebook performs the following main stages:

1. Load and inspect the Azure Functions workload dataset.
2. Aggregate the complete workload by day and minute.
3. Construct a platform-level time-series.
4. Create lag, rolling-window and time-based forecasting features.
5. Create a five-minute-ahead workload target.
6. Apply chronological training and testing with a five-observation purge.
7. Train and evaluate Moving Average, ARIMA and XGBoost forecasting models.
8. Use XGBoost forecasts for predictive scaling.
9. Compare fixed, reactive and predictive scaling strategies.
10. Perform sensitivity analysis on resource-unit capacity and the fixed-provisioning baseline.
11. Export forecasting, scaling and evaluation results.

## Forecasting Models

The following forecasting approaches are compared:

- Moving Average baseline
- ARIMA(1,0,1)
- XGBoost

Forecasting performance is evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Square Error (RMSE)
- Mean Absolute Percentage Error (MAPE)

## Temporal Validation

The study uses a chronological 80:20 validation design with a five-observation purge before the test period.

Final split:

- Training observations: 16,071
- Purged observations: 5
- Test observations: 4,019

An explicit temporal-validation check confirms that the latest training-target timestamp occurs before the first test observation.

## Scaling Evaluation

The scaling simulator compares:

- Fixed provisioning
- Reactive scaling
- Predictive scaling using XGBoost forecasts

The primary simulation assumes a capacity of **50,000 invocations per resource unit**, with fixed provisioning based on the **75th percentile of training demand**.

The strategies are evaluated using:

- Under-provisioning
- Over-provisioning
- Cost proxy based on cumulative allocated resource units
- Average utilisation
- Scaling frequency
- Total scaling adjustment magnitude

## Sensitivity Analysis

Sensitivity analysis evaluates:

- Resource-unit capacities of 40,000, 50,000 and 60,000 invocations per unit.
- Fixed-provisioning baselines at the 50th, 75th and 90th percentiles of training demand.

These tests are used to examine how dependent the engineering results are on the main simulator assumptions.

## How to Reproduce the Experiment

1. Open `COM_7303_Project.ipynb` in Google Colab.
2. Obtain the Azure Functions Dataset 2019 from the public dataset source above.
3. Upload `invocations_per_function_md.feather` to the Colab environment.
4. Run the notebook cells sequentially from the beginning.
5. Review the generated forecasting metrics, scaling metrics, figures and exported CSV files.

The notebook contains the data preparation, feature engineering, model configuration, temporal validation, scaling simulation and sensitivity-analysis procedures used in the dissertation.

## Scope and Limitations

This repository contains a research prototype rather than a production Azure auto-scaling controller.

The implementation:

- uses platform-level aggregated workload demand;
- uses invocation count as the main workload signal;
- does not reproduce the internal Azure Functions control plane;
- does not model actual Azure pricing;
- does not model provisioning delay, cooldown behaviour or maximum-capacity constraints;
- uses the five-minute forecasting horizon as a controlled experimental assumption.

The results should therefore be interpreted as controlled prototype evidence under the documented assumptions.

## Reproducibility

The repository is provided to make the implementation and methodological decisions used in the dissertation transparent and reproducible. The public workload source, preprocessing logic, forecasting configurations, temporal-validation procedure, scaling assumptions and evaluation metrics are documented in the notebook.
