# Medical insurance charges · Model comparison

[Open the experiment](15_5_medical_insurance_cost_pred.ipynb) · [Inspect the data](insurance.csv) · [Dependencies](requirements.txt)

**Does predicting log charges improve a random forest?** In this notebook the answer depends on how errors are measured. A log transformation reduces the average absolute error while slightly increasing the penalty for large misses.

## Saved test results

| Estimator | MAE | RMSE | R² |
| --- | ---: | ---: | ---: |
| Linear regression | 4,177.046 | 5,956.343 | 0.807 |
| Tuned random forest | 2,380.210 | **4,267.305** | **0.901** |
| Random forest with log target | **1,960.704** | 4,283.830 | 0.900 |

The log model applies `log1p` to the training target and `expm1` to convert predictions back to the original scale. Its MAE drops by about 420 units relative to the tuned forest. RMSE rises by about 17 units. Inspecting residuals in the upper range of charges would help explain the trade-off.

## Run the notebook

In a fresh Python environment, run these commands from the repository root so the notebook can find `insurance.csv`.

```bash
python -m pip install -r requirements.txt
python -m notebook 15_5_medical_insurance_cost_pred.ipynb
```

Run the cells in order. The notebook uses an 80/20 split and includes preprocessing, model comparison, grid search and target transformation. The table above records the saved test outputs. Use a fresh evaluation set if choosing between models after reviewing these scores.

For a script-based example with a saved pipeline and a prediction command, see [Insurance EDA and Cost Prediction](https://github.com/Mousam098/Insurance-EDA-and-Cost-Prediction).
