# ScoreSense - Student Performance Predictor

ScoreSense is an end-to-end machine-learning web application that estimates a student's mathematics score from demographic, academic, and preparation-related inputs. It combines a reproducible scikit-learn preprocessing pipeline with a Flask interface for real-time predictions.

**Live demo:** [student-performance-predictor-4nv3.onrender.com](https://student-performance-predictor-4nv3.onrender.com)

## Highlights

- End-to-end data ingestion, preprocessing, training, and prediction workflow
- Regression model comparison with `GridSearchCV`
- Mixed-feature preprocessing with imputation, one-hot encoding, and scaling
- Persisted model and preprocessing artifacts for consistent inference
- Responsive Flask interface for interactive predictions
- Docker configuration ready for deployment to Render or another container platform

## How it works

The application uses the following inputs to estimate a maths score:

- Gender
- Race or ethnicity group
- Parental level of education
- Lunch type
- Test-preparation status
- Reading score
- Writing score

During training, categorical fields are imputed and one-hot encoded; numeric scores are median-imputed and standardized. Multiple regressors are evaluated, and the selected model plus its fitted preprocessor are stored in `artifacts/`.

## Project structure

```text
mlproject/
|-- application.py                 # Flask application and routes
|-- Dockerfile                     # Production container setup
|-- requirements.txt               # Pinned Python dependencies
|-- artifacts/
|   |-- model.pkl                  # Trained regression model
|   `-- preprocessor.pkl           # Fitted preprocessing pipeline
|-- notebook/
|   |-- data/stud.csv              # Source dataset
|   |-- 1 . EDA STUDENT PERFORMANCE .ipynb
|   `-- 2. MODEL TRAINING.ipynb
|-- src/
|   |-- components/                # Ingestion, transformation, training
|   |-- pipeline/                  # Training and prediction pipelines
|   |-- exception.py               # Custom error handling
|   |-- logger.py                  # Application logging
|   `-- utils.py                   # Serialization and model evaluation helpers
|-- static/styles.css              # Application styling
`-- templates/                     # Flask HTML templates
```

## Run locally

### 1. Create and activate a virtual environment

**Windows (PowerShell)**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS/Linux**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Start the application

```bash
python application.py
```

Open `http://127.0.0.1:5000` in your browser.

> The tracked `artifacts/model.pkl` and `artifacts/preprocessor.pkl` files are required for predictions. If they are missing, train the pipeline before running the web application.

## Retrain the model

The training workflow reads `notebook/data/stud.csv`, creates train/test splits, fits the preprocessor, compares candidate regressors, and writes new artifacts.

```bash
python -m src.components.data_ingestion
```

This regenerates files in `artifacts/`, including `model.pkl` and `preprocessor.pkl`.

## Run with Docker

Docker uses Python 3.12 and Gunicorn, matching the project runtime and providing a production-oriented WSGI server.

```bash
docker build -t scoresense .
docker run --rm -p 10000:10000 -e PORT=10000 scoresense
```

Open `http://localhost:10000`.

The `.dockerignore` intentionally keeps `artifacts/` in the build context because the application loads the trained model at runtime.

## Deploy to Render

1. Push this repository to GitHub, including the contents of `artifacts/`.
2. In Render, create a **Web Service** from the repository.
3. Select **Docker** as the runtime. Render will build the root `Dockerfile`.
4. Deploy the service. The container runs `application:application` through Gunicorn and binds to Render's `PORT` value.

No additional start command is required because it is defined in the `Dockerfile`.

**Live deployment:** [https://student-performance-predictor-4nv3.onrender.com](https://student-performance-predictor-4nv3.onrender.com)

## Tech stack

- Python 3.12
- Flask and Gunicorn
- pandas, NumPy, scikit-learn
- XGBoost and CatBoost
- Docker

## Notes

- Dependency versions are pinned in `requirements.txt` to keep the serialized scikit-learn artifacts compatible with the runtime.
- The prediction route accepts `GET` to display the form and `POST` to generate a maths-score estimate.
- This project is intended for educational and portfolio use; predictions are estimates and should not be used for high-stakes academic decisions.
