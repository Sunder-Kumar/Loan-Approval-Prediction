# Loan Approval Prediction

This project is a small Flask web application that predicts whether a loan
application will be approved or rejected. It collects applicant and financial
information in a web form, passes those values to a saved scikit-learn model,
displays the prediction, and stores the submitted information and result in a
local SQLite database.

The project has two related parts:

1. **Model development** in `Loan_Approval_Prediction.ipynb`: explores and
   prepares the dataset, compares classifiers, trains a Random Forest model,
   and saves it as `model.pkl`.
2. **Prediction web app** in `app.py`: loads the saved model and serves the
   form and predictions. The web app does not train the model each time it
   starts.

## Project files

| File or folder | Purpose |
| --- | --- |
| `app.py` | Flask application entry point. Loads `model.pkl`, renders the home page, accepts form submissions at `/predict`, prepares model input, gets a prediction, and saves the request and result. |
| `sql.py` | SQLite helper functions. Creates the `clients` and `classification_results` tables, connects to the database, inserts records, and provides a helper to fetch prediction results. |
| `model.pkl` | Serialized, trained scikit-learn model loaded by `app.py` using joblib. Keep it in the project root; the app needs it to start. |
| `LoanApprovalPrediction.db` | Local SQLite database. The app creates the tables if they do not exist and adds records after predictions. |
| `templates/index.html` | Jinja/HTML page containing the input form and the area that displays the prediction. |
| `static/style.css` | Styling for the web form and result page. |
| `requirement.txt` | Python package list used to install the app's dependencies. Its name is singular: `requirement.txt`. |
| `Loan_Approval_Prediction.ipynb` | Notebook documenting dataset exploration, preprocessing, classifier comparison, model evaluation, and model saving. |
| `loan_approval_dataset.csv` | Source dataset used by the notebook to train the model. |
| `transformed_data.csv` | Processed dataset exported by the notebook. |
| `app.png` | Image asset/documentation screenshot; it is not required by the Flask code to run. |
| `LoanPrediction.pptx` | Presentation about the project; it is not required by the Flask code to run. |
| `LICENSE` | License information for the project. |

## How a prediction works

1. On startup, `app.py` loads `model.pkl` and calls `create_tables()` from
   `sql.py`.
2. Visiting `/` renders `templates/index.html` with an empty form.
3. Submitting the form sends the applicant's fields to the `/predict` route.
4. `app.py` converts the submitted numeric values to integers and arranges
   them into a pandas DataFrame. It aligns the DataFrame columns with the
   feature columns expected by the model.
5. The model predicts a class. The route turns that class into the displayed
   text `Approved` or `Rejected`.
6. `sql.py` creates a UUID for the applicant, stores the submitted values in
   `clients`, and stores the displayed result in `classification_results`.
7. The same page is rendered again with the result.

The database is local to this project and does not require a separate database
server. It is accessed through Python's built-in `sqlite3` module.

## Run the web application

Run these commands from the project root using PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirement.txt
.\.venv\Scripts\python.exe app.py
```

If `.venv` already exists, skip the first command. When Flask starts, open
**http://127.0.0.1:5000** in a browser. Stop the local server with `Ctrl+C`.

Run the app from the project root so that the relative paths to `model.pkl` and
`LoanApprovalPrediction.db` resolve correctly. If model loading fails after
installing the packages, check that the installed scikit-learn version is
compatible with the version used to create `model.pkl`.

## Model training notebook

The notebook describes a dataset with 4,269 observations. It removes the
`loan_id` field, one-hot encodes categorical features, and uses `loan_status`
as the target. It evaluates Logistic Regression, Decision Tree, Random Forest,
Gradient Boosting, and Support Vector Machine classifiers, then trains a
Random Forest and saves it as `model.pkl` with joblib.

To rerun the notebook from the beginning, it expects a file named
`loan_approval_dataset.csv` in the project root. Run the notebook cells in
order; it exports `transformed_data.csv` and overwrites `model.pkl`. The
existing `model.pkl` is enough to run the web app without rerunning the
notebook.

## Feature and prediction encodings

The notebook encodes the target as `loan_status_ Rejected`: `1` means
**Rejected** and `0` means **Approved**. The app maps those values to the same
displayed results. The notebook's `education_ Not Graduate` feature is `1` for
Not Graduate and `0` for Graduate; the form uses those same values.