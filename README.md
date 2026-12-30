# Cardiac Risk Communication Assistant Using Machine Learning and LLM

## Project Overview

The Cardiac Risk Communication Assistant is an academic project that
combines a Machine Learning classifier with a Large Language Model
(LLM). It estimates the likelihood of heart disease from selected
patient health attributes and generates two forms of AI-assisted
explanations: a patient-friendly explanation and a concise clinical
summary intended for physician review.

A Random Forest Classifier is trained using the UCI Heart Disease
dataset. The Qwen 2.5-3B Instruct model is then used to generate
natural-language explanations based on the model output and supplied
patient measurements. A Gradio interface provides an interactive
demonstration.

> **Important:** This is an academic prototype, not a medical diagnostic
> system. Its predictions and generated explanations must not be used to
> make medical decisions.

## Project Objectives

-   Retrieve and explore the UCI Heart Disease dataset.
-   Clean and prepare the data for classification.
-   Perform exploratory data analysis (EDA).
-   Train a Random Forest classification model.
-   Estimate a model-based likelihood of heart disease.
-   Categorize the model probability into Low, Moderate, and High
    levels.
-   Generate patient-friendly explanations using an LLM.
-   Generate concise clinical-style summaries for physician review.
-   Demonstrate the workflow through a Gradio interface.

## Technologies and Libraries

-   **Language:** Python
-   **Data handling:** Pandas, NumPy
-   **Visualization:** Matplotlib, Seaborn
-   **Machine Learning:** Scikit-learn (Random Forest Classifier)
-   **Dataset access:** ucimlrepo
-   **LLM:** Qwen 2.5-3B Instruct
-   **LLM framework:** Hugging Face Transformers
-   **Model execution:** PyTorch
-   **Interface:** Gradio
-   **Development environment:** Jupyter Notebook

## Dataset

This project uses the **UCI Heart Disease dataset**, retrieved through
the `ucimlrepo` Python package (dataset ID: 45).

Dataset page: https://archive.ics.uci.edu/dataset/45/heart+disease

The notebook combines the dataset features and target, checks missing
values, removes rows with missing values, and creates a binary target
variable:

-   `0`: no heart disease indicated by the original target
-   `1`: heart disease indicated by the original target

The analysis uses health attributes such as age, sex, chest pain type,
resting blood pressure, cholesterol, fasting blood sugar, resting ECG,
maximum heart rate, exercise-induced angina, ST depression, ST slope,
number of major vessels, and thallium test result.

## Project Workflow

### 1. Data collection and preparation

The UCI dataset is fetched with `fetch_ucirepo(id=45)`. Features and
target values are combined into a Pandas DataFrame. The notebook
inspects data types, descriptive statistics, target distribution, and
missing values before removing incomplete rows.

### 2. Exploratory Data Analysis

The notebook includes visualizations for:

-   Heart disease target distribution.
-   Age distribution by target class.
-   Cholesterol, resting blood pressure, and maximum heart rate
    comparisons.
-   Correlation heatmap.

### 3. Machine Learning model

A `RandomForestClassifier` with 200 estimators is trained. The data is
split into training and testing sets using an 80:20 split, with
stratification and `random_state=42`.

The notebook evaluates the model using:

-   Accuracy score.
-   Classification report.
-   Feature-importance visualization.

The actual evaluation values are printed when the notebook is executed;
they are not hard-coded in this README.

### 4. Risk estimation

The `get_risk()` function uses the classifier's predicted probability to
assign one of three labels:

-   **Low:** probability below 0.33
-   **Moderate:** probability from 0.33 to below 0.66
-   **High:** probability of 0.66 or above

It also checks selected measurements and returns warning flags for
cholesterol, resting blood pressure, fasting blood sugar,
exercise-induced angina, and ST depression. These labels and thresholds
are part of this project implementation and are not clinically validated
risk categories.

### 5. Large Language Model integration

The notebook loads `Qwen/Qwen2.5-3B-Instruct` using Hugging Face
Transformers.

Two explanation functions are implemented:

-   **Patient explanation:** asks the LLM to explain selected
    measurements and the model-estimated risk level in simple, calm
    language.
-   **Doctor summary:** asks the LLM to produce a concise clinical-style
    summary using the supplied measurements and model output.

The prompts instruct the model not to add unsupported patient details or
make diagnoses. Generated text may nevertheless be inaccurate and
requires independent review.

### 6. Visualization and interactive demo

The notebook includes a comparison chart for selected patient values and
reference thresholds. It also defines a Gradio interface that accepts
patient attributes and displays a risk summary, patient explanation, and
doctor summary.

## Repository Contents

``` text
cardiac-risk-communication-assistant/
├── Cardiac_LLM_CIA2.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── images/
    ├── eda.png
    ├── model-results.png
    └── gradio-interface.png
```

The `images/` directory and screenshot names are suggested additions.
Include them only after adding the corresponding screenshots. The
notebook filename can be adjusted to match the file uploaded to the
repository.

## Installation and Execution

### 1. Clone the repository

Replace `YOUR_USERNAME` with your GitHub username:

``` bash
git clone https://github.com/YOUR_USERNAME/cardiac-risk-communication-assistant.git
cd cardiac-risk-communication-assistant
```

### 2. Create and activate a virtual environment (recommended)

**Windows:**

``` bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS/Linux:**

``` bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

``` bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

``` bash
jupyter notebook
```

Open the notebook and run its cells in order.

The notebook downloads the dataset through `ucimlrepo` and loads the
Qwen model from Hugging Face. The model download can be large and may
require substantial RAM or GPU memory. The notebook uses `torch.float16`
and `device_map="auto"`; hardware and environment compatibility may
affect execution.

## Limitations

-   The model is trained and evaluated on the dataset used in this
    academic project; performance may not generalize to other
    populations or clinical settings.
-   The risk bands and warning flags are project-defined and are not
    clinically validated.
-   The LLM may generate incorrect, incomplete, or misleading
    explanations.
-   The application has not been clinically validated or approved for
    medical use.
-   Running the LLM may require significant memory and computing
    resources.

## Disclaimer

This repository is for academic and educational purposes only. It is not
intended to diagnose, prevent, monitor, or treat any medical condition.
Do not enter real patient information or rely on its outputs for
healthcare decisions. Consult a qualified healthcare professional for
medical advice.

## Author

**Muhammed Nishwan M.**\
M.Sc. Computer Science (Big Data Analytics)\
Central University of Rajasthan

## Project Category

Academic Project \| Data Analytics \| Machine Learning \| Generative AI
\| Healthcare
