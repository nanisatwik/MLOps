# MLflow Lab 1: Tracking, Saving and Serving a Model

In this lab I used MLflow to keep track of machine learning experiments, save trained models, and turn a model into a small web service that returns predictions.

All models are trained on scikit-learn's **diabetes dataset**, which predicts how much a patient's diabetes will progress over a year.

---

## What I did

### 1. Tracked training runs
Every time a model was trained, MLflow recorded its settings, its scores and the model itself. All runs show up in the MLflow dashboard.

![Runs list](screenshots/01_runs_list.png)

The red ✗ runs are my first attempts, which failed because of an MLflow version issue (explained below). The green ✓ runs are after the fix.

### 2. Looked inside a run
Each run stores the model's settings (parameters), how well it did (metrics), and the saved model.

![Run details](screenshots/02_starter_run_details.png)

### 3. Served the model as an API
I started a local model server with `mlflow models serve`. It runs on my laptop and answers prediction requests.

![Model server running](screenshots/06_model_server_running.png)

Then I sent it the test patients' data and got a prediction back for each one.

![Predictions from the served model](screenshots/05_served_predictions.png)

---

## My changes to the lab

### Change 1: Measured the model on test data
The original lab only recorded **training** scores, which means the model was graded on data it had already seen. That makes it look better than it really is.

I added two test metrics, `test_rmse` and `test_r2`, which measure the model on data it had never seen.

| Score | Training | Test |
|---|---|---|
| R² (higher is better) | 0.53 | 0.45 |

The model does worse on new data. Without this change, the lab would never show that.

![Test metrics in MLflow](screenshots/04_test_metrics.png)

### Change 2: Fixed a misleading model name
The original code registered the model as **"RandomForest"**, but the model is actually a **Linear Regression**. I renamed it to `DiabetesLinearRegression`.

![Old and new model names](screenshots/03_model_renamed.png)

### Change 3: Made the lab work with the latest MLflow (3.x)
The lab was written for an older MLflow version, so a few things broke. I fixed them:

- **Saving the model failed.** The new MLflow blocks some model types unless you mark them as trusted. I added `skops_trusted_types` so the random forest model could be saved.
- **A setting was renamed.** I replaced the old `artifact_path` with the new `name=` option.
- **Two servers wanted the same port.** The dashboard and the model server both used port 5001, so I moved the model server to **5002**.
- **The prediction request format changed.** I updated the request to use the `instances` format that MLflow 3.x expects.

---

## How to run it

**1. Set up the environment**
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**2. Run the notebooks**
- Run all cells in `starter.ipynb`, except the `!mlflow ui` cells.
- Run Steps 2–4 in `serving.ipynb`.

**3. Open the dashboard** (in a new terminal)
```bash
mlflow ui --port 5001
```
Then go to http://127.0.0.1:5001

**4. Start the model server** (in another new terminal)
```bash
export MLFLOW_TRACKING_URI=sqlite:///mlflow.db
mlflow models serve --env-manager=local -m models:/DiabetesLinearRegression/1 -h 127.0.0.1 -p 5002
```

**5. Get predictions**
Run Step 7 in `serving.ipynb`.

---

## Tools used
Python 3.14 · MLflow 3.18 · scikit-learn · VS Code