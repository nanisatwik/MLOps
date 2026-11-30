# MLflow Lab 1 – Experiment Tracking and Model Serving

## What this lab does
- Trains scikit-learn models on the diabetes dataset and tracks them with MLflow (parameters, metrics, models).
- Loads a saved model back from MLflow using its run ID.
- Registers a model and serves it as a REST API with `mlflow models serve`, then sends it test data for predictions.

## My changes
1. **Logged test metrics (test RMSE and test R²).** The original lab only logged training metrics, which overstate performance. Result: training R² = 0.53, test R² = 0.45, so the model does worse on unseen data than training scores suggest.
2. **Fixed the registered model name.** It was registered as "RandomForest" but is a LinearRegression. Renamed to `DiabetesLinearRegression`.
3. **Made the lab work with MLflow 3.x:**
   - Added `skops_trusted_types` so the random forest model can be saved (the new MLflow blocks it otherwise).
   - Replaced the deprecated `artifact_path` with `name=`.
   - Served the model on port 5002 so it doesn't clash with the MLflow UI on 5001.
   - Sent prediction requests using the `instances` format expected by MLflow 3.x.

## How to run
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
1. Run `starter.ipynb`, then Steps 2–4 of `serving.ipynb`.
2. Dashboard: `mlflow ui --port 5001`
3. Serve the model (in a new terminal):
   `export MLFLOW_TRACKING_URI=sqlite:///mlflow.db`
   `mlflow models serve --env-manager=local -m models:/DiabetesLinearRegression/1 -h 127.0.0.1 -p 5002`
4. Run Step 7 of `serving.ipynb` to get predictions.

## Screenshots
See the `screenshots/` folder.