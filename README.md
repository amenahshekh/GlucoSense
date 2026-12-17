# GlucoSense -- AI-Powered Diabetes Prediction API

**Submitted by:** Amna Majeed\
**Registration No.:** 04162113016

------------------------------------------------------------------------

## 1. Project Overview

GlucoSense is an AI-powered Diabetes Classification API developed using
**FastAPI** and **Machine Learning**. It integrates a trained **Random
Forest Classifier** to predict diabetes classification based on patient
health information.

The API loads a pre-trained machine learning model and its corresponding
Min-Max Scaler, validates incoming patient data using Pydantic,
preprocesses the input, and returns prediction results in JSON format.

GlucoSense provides dedicated endpoints for API access, health
monitoring, model information, and diabetes prediction.

### Technologies Used

-   Python
-   FastAPI
-   Uvicorn
-   Scikit-learn
-   Pandas
-   NumPy
-   Joblib
-   Pydantic
-   Git and GitHub

------------------------------------------------------------------------

## 2. Project Evidence

Screenshots demonstrating application execution and API testing are
stored in the repository's `screenshots/` directory. They are included
below in the relevant sections.

The evidence covers application startup, API endpoints, model
information, both prediction outcomes, and input validation.

------------------------------------------------------------------------

## 3. Project Structure

``` text
GlucoSense/
│
├── app/
│   ├── __init__.py
│   ├── glucoSense.py
│   ├── model_loader.py
│   ├── schemas.py
│   └── test_api.py
│
├── models/
│   ├── diabetes_model_randomForest.pkl
│   └── scaler.pkl
│
├── screenshots/
│   ├── 01_app_start.png
│   ├── 02_welcome.png
│   ├── 03_health.png
│   ├── 04_model_info.png
│   ├── 05_no_diabetes.png
│   ├── 06_diabetes_detected.png
│   ├── 07_invalid_bmi.png
│   └── 08_missing_value.png
│
├── .gitignore
├── requirements.txt
└── README.md
```

------------------------------------------------------------------------

## 4. Model and Preprocessing

  Component            Description
  -------------------- -----------------------------------
  **Model**            Random Forest Classifier
  **Task**             Binary Classification
  **Input Features**   15
  **Preprocessing**    Min-Max Scaling
  **Model File**       `diabetes_model_randomForest.pkl`
  **Scaler File**      `scaler.pkl`

The saved scaler transforms incoming patient data using the same
preprocessing approach used during model training.

The API returns one of two classes:

-   **`0`** -- No Diabetes
-   **`1`** -- Diabetes

------------------------------------------------------------------------

## 5. Installation Instructions

### Step 1: Clone the repository

``` bash
git clone https://github.com/amenahshekh/GlucoSense.git
cd GlucoSense
```

### Step 2: Create a virtual environment

``` bash
python -m venv .venv
```

### Step 3: Activate the environment

For Windows PowerShell:

``` powershell
.venv\Scripts\Activate.ps1
```

### Step 4: Install dependencies

``` bash
python -m pip install -r requirements.txt
```

### Step 5: Run the application

``` bash
python -m uvicorn app.glucoSense:app --reload
```

The API will be available at:

``` text
http://127.0.0.1:8000
```

Interactive API documentation is normally available at:

``` text
http://127.0.0.1:8000/docs
```

------------------------------------------------------------------------

## 6. API Endpoints

  HTTP Method   Endpoint     Description
  ------------- ------------ -----------------------------------------------
  `GET`         `/`          Returns a welcome message
  `GET`         `/health`    Checks API health status
  `GET`         `/model`     Returns deployed model information
  `POST`        `/predict`   Accepts patient data and returns a prediction

### 6.1 Welcome Endpoint (`GET /`)

Returns project information and confirms that the GlucoSense API is
active.

### 6.2 Health Check Endpoint (`GET /health`)

Checks the API's operational status and whether the machine learning
model is loaded.

### 6.3 Model Information Endpoint (`GET /model`)

Returns information about the deployed model, classification task, and
model loading status.

### 6.4 Prediction Endpoint (`POST /predict`)

Accepts patient information in JSON format and returns the predicted
diabetes classification.

The request contains **15 features**:

`age`, `sex`, `bmi`, `systolic_bp`, `diastolic_bp`, `fasting_glucose`,
`hba1c`, `fasting_insulin`, `total_cholesterol`, `hdl`, `ldl`,
`triglycerides`, `smoker`, `physically_active`,
`family_history_diabetes`.

------------------------------------------------------------------------

## 7. API Testing Using cURL

The GlucoSense API was tested using PowerShell `curl.exe` commands.
Testing covered application startup, endpoint responses, model
information, both prediction outcomes, and input validation.

### 7.1 Application Startup

This screenshot shows the application startup in the terminal.

![Application startup](screenshots/01_app_start.png)

### 7.2 Welcome Endpoint

This screenshot demonstrates the response from the `GET /` welcome
endpoint.

![Welcome endpoint response](screenshots/02_welcome.png)

### 7.3 Health Check

This screenshot demonstrates the response from the `GET /health`
endpoint.

![Health check response](screenshots/03_health.png)

### 7.4 Model Information

This screenshot shows the deployed machine learning model information
returned by the `GET /model` endpoint.

![Model information response](screenshots/04_model_info.png)

### 7.5 Prediction Testing

#### Test Case 1: No Diabetes

This test demonstrates a prediction response classified as **No Diabetes
(`0`)**.

![No Diabetes prediction](screenshots/05_no_diabetes.png)

#### Test Case 2: Diabetes Detected

This test demonstrates a prediction response classified as **Diabetes
(`1`)**.

![Diabetes detected prediction](screenshots/06_diabetes_detected.png)

### 7.6 Input Validation Testing

#### Test Case 3: Invalid BMI

This test demonstrates validation handling for an invalid BMI value.

![Invalid BMI validation](screenshots/07_invalid_bmi.png)

#### Test Case 4: Missing Required Value

This test demonstrates validation handling when a required input field
is missing.

![Missing required value validation](screenshots/08_missing_value.png)

### Testing Summary

The API was tested for successful endpoint responses, model integration,
both prediction outcomes, and input validation. The screenshots above
provide visual evidence of the application's execution and testing
results.

------------------------------------------------------------------------

## 8. Input Validation and Error Handling

Pydantic schemas are used to validate incoming patient information
before prediction. Validation includes:

-   Required input fields
-   Age range validation
-   Positive values for applicable health measurements
-   Binary values for categorical inputs

Invalid values and missing required fields are rejected with **HTTP
422** validation responses where the corresponding schema constraints
are defined.

------------------------------------------------------------------------

## 9. GitHub Repository

**Repository:** <https://github.com/amenahshekh/GlucoSense>

------------------------------------------------------------------------

## 10. Disclaimer

GlucoSense is developed for educational and demonstration purposes by
**Amna Majeed (04162113016)**. Its machine learning predictions are not
a substitute for professional medical diagnosis.
