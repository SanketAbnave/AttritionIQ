# AttritionIQ --- HR Workforce Analytics Pipeline

An end-to-end HR workforce analytics project that organizes employee
data, prepares it for analysis, explores workforce patterns, and
supports employee attrition analysis through machine learning and
business intelligence.

> **Project status:** Portfolio / demonstration project\
> **Primary focus:** HR analytics, data engineering workflow,
> exploratory data analysis, machine learning, and dashboard reporting

------------------------------------------------------------------------

## Table of Contents

-   [Project Overview](#project-overview)
-   [Problem Statement](#problem-statement)
-   [Project Objectives](#project-objectives)
-   [Architecture](#architecture)
-   [Technology Stack](#technology-stack)
-   [Data Architecture](#data-architecture)
-   [End-to-End Workflow](#end-to-end-workflow)
-   [Machine Learning Approach](#machine-learning-approach)
-   [Applications and Outputs](#applications-and-outputs)
-   [Project Structure](#project-structure)
-   [Setup and Installation](#setup-and-installation)
-   [Configuration](#configuration)
-   [Running the Project](#running-the-project)
-   [Security Practices](#security-practices)
-   [Design Decisions](#design-decisions)
-   [Limitations and Notes](#limitations-and-notes)
-   [Future Enhancements](#future-enhancements)
-   [Author](#author)

------------------------------------------------------------------------

## Project Overview

**AttritionIQ** is an HR workforce analytics pipeline designed to bring
employee information from source files into a structured analytics
environment. The architecture uses **AWS S3** as the raw data landing
zone, **Snowflake** as the central data warehouse, and **Python** for
exploratory data analysis (EDA), feature engineering, and machine
learning.

The prepared data is used by two reporting interfaces:

-   **Streamlit + Plotly:** an interactive dashboard and attrition
    prediction demonstration.
-   **Power BI:** an executive-facing dashboard for workforce reporting.

The project also uses Git and GitHub for source-code version control and
project documentation.

## Problem Statement

Employee attrition can affect workforce stability and organizational
planning. Employee-related information may arrive in separate CSV or
Excel files and may contain inconsistent formatting, duplicate records,
or data types that need correction before analysis.

AttritionIQ establishes a structured workflow to:

1.  Store uploaded source files in a durable raw-data location.
2.  Load source data into Snowflake raw tables.
3.  clean and standardize the data using Snowflake SQL.
4.  Combine the prepared datasets into an analysis-ready table.
5.  Explore workforce patterns and prepare features in Python.
6.  Apply a machine learning approach to the attrition classification
    problem.
7.  Present analytical results through Streamlit and Power BI.

## Project Objectives

-   Build a layered data pipeline from raw files to analysis-ready data.
-   Use AWS S3 as a reusable raw-data storage layer.
-   Use Snowflake to maintain raw, clean, and final analytical tables.
-   Apply SQL transformations for cleaning, type casting, and joining.
-   Use Python and Pandas for EDA and feature engineering.
-   Use Scikit-learn for model development.
-   Apply SMOTE to address class imbalance in the training data.
-   Present workforce insights through interactive and executive-facing
    dashboards.
-   Maintain project code and documentation using GitHub.

## Architecture

The project follows this high-level flow:

``` text
Messy Source Files (CSV / XLSX)
              |
              v
       AWS S3 Raw Data Lake
              |
          Copy into
              |
              v
       Snowflake RAW Tables
              |
       SQL cleaning / ETL
              |
              v
      Snowflake CLEAN Tables
              |
          Join tables
              |
              v
       hr_attrition_final
        (Analysis-ready)
              |
          Connector
              |
              v
       Python EDA + ML
       (Random Forest + SMOTE)
          /      |       \
         v       v        v
    Streamlit  Power BI  GitHub
    Dashboard  Executive Code + Docs
    + Prediction Dashboard
```

The architecture diagram in the project design document (page 1) shows
the same sequence: source files are uploaded to S3, copied into
Snowflake raw tables, transformed into clean tables, joined into
`hr_attrition_final`, and then consumed by Python, Streamlit, Power BI,
and GitHub-related project assets.

## Technology Stack

  -----------------------------------------------------------------------
  Layer                   Technology              Purpose
  ----------------------- ----------------------- -----------------------
  Raw storage             AWS S3                  Durable raw-data
                                                  landing zone

  Data warehouse          Snowflake               Central storage for
                                                  raw, clean, and final
                                                  tables

  Data transformation     SQL (Snowflake)         Cleaning, type casting,
                                                  and merging tables

  Analysis and machine    Python, Pandas,         EDA, feature
  learning                Scikit-learn            engineering, and model
                                                  training

  Class-imbalance         SMOTE                   Addresses the minority
  handling                (`imbalanced-learn`)    attrition class

  Interactive application Streamlit, Plotly       Live dashboard and
                                                  prediction
                                                  demonstration

  BI reporting            Power BI                Executive-facing
                                                  workforce dashboard

  Version control         Git, GitHub             Code history,
                                                  collaboration, and
                                                  portfolio documentation
  -----------------------------------------------------------------------

## Data Architecture

The project design defines three data layers in Snowflake.

### 1. Raw layer

The raw layer retains copies of the uploaded source files, including
their original inconsistencies.

  -----------------------------------------------------------------------
  Table                               Description
  ----------------------------------- -----------------------------------
  `employee_info`                     Raw employee information

  `performance_attendance`            Raw performance and attendance
                                      information

  `salary_details`                    Raw salary information
  -----------------------------------------------------------------------

**Purpose:** Preserve the source data so that it remains available
independently of downstream cleaning and transformations.

### 2. Clean layer

The clean layer contains standardized versions of the raw tables.

  -----------------------------------------------------------------------
  Table                               Description
  ----------------------------------- -----------------------------------
  `employee_info_clean`               Trimmed, type-cast, and
                                      deduplicated employee information

  `performance_clean`                 Cleaned performance and attendance
                                      information

  `salary_clean`                      Cleaned salary information
  -----------------------------------------------------------------------

**Purpose:** Prepare consistent datasets for reliable joins and
analysis.

### 3. Final layer

  Table                  Description
  ---------------------- --------------------------------
  `hr_attrition_final`   Joined, analysis-ready dataset

The final table is the shared analytical dataset used by Python,
Streamlit, and Power BI.

> **Note:** The architecture document identifies these table names and
> their roles. Add the actual column definitions, join keys, and
> transformation rules to this README when those implementation details
> are finalized.

## End-to-End Workflow

### Step 1 --- Source data

The pipeline starts with employee-related CSV and Excel files. These
files may require cleaning before they can be used for analysis.

### Step 2 --- Upload to AWS S3

The source files are uploaded to an AWS S3 bucket, which acts as the raw
data lake and durable landing zone.

### Step 3 --- Load data into Snowflake raw tables

The source data is copied from S3 into the corresponding Snowflake raw
tables:

-   `employee_info`
-   `performance_attendance`
-   `salary_details`

### Step 4 --- Transform data using Snowflake SQL

SQL transformations are used to prepare clean tables. The documented
operations include:

-   Trimming inconsistent text values.
-   Converting columns to appropriate data types.
-   Removing duplicate records.
-   Preparing the datasets for downstream joins.

The resulting tables are:

-   `employee_info_clean`
-   `performance_clean`
-   `salary_clean`

### Step 5 --- Build the final analytical table

The clean datasets are joined into `hr_attrition_final`. This final
table is the analysis-ready source for Python, Streamlit, and Power BI.

### Step 6 --- Perform EDA and feature engineering in Python

Python and Pandas are used to explore the final dataset and prepare
model features. Scikit-learn is used for machine learning development.

### Step 7 --- Handle class imbalance and train the model

The architecture specifies SMOTE for handling the minority
`Attrition = Yes` class and Random Forest as the machine learning
approach.

SMOTE should be applied only to the training data after the train/test
split. The test set should retain the original class distribution so
that evaluation reflects the data distribution being tested.

### Step 8 --- Present the results

The project design identifies two reporting outputs:

-   Streamlit with Plotly for an interactive dashboard and prediction
    demonstration.
-   Power BI for an executive-facing dashboard.

GitHub stores the project code and documentation.

## Machine Learning Approach

The documented machine learning components are:

-   **Python:** model-development environment.
-   **Pandas:** data exploration and preparation.
-   **Scikit-learn:** machine learning workflow and Random Forest
    implementation.
-   **SMOTE (`imbalanced-learn`):** class-imbalance handling for the
    minority attrition class.

### Why class imbalance matters

In an attrition dataset, the number of employees who leave may be much
smaller than the number who stay. A model trained on imbalanced data can
favor the majority class and perform poorly at identifying employees in
the minority class.

SMOTE is included in the architecture to address this imbalance during
model training.

### Evaluation

Evaluate the classifier using metrics that show performance on both
classes, not accuracy alone. Suitable metrics include:

-   Precision
-   Recall
-   F1-score
-   Confusion matrix
-   ROC-AUC, where appropriate

The architecture document does not specify final model scores, a
train/test split, model hyperparameters, or the exact feature list. Add
those values only after confirming them from the implemented training
code and evaluation results.

## Applications and Outputs

### Streamlit dashboard

The Streamlit application is intended to provide an interactive
dashboard and prediction demonstration. Plotly is included for
interactive visualizations.

### Power BI dashboard

Power BI is used to create an executive-facing view of workforce
information and attrition-related reporting.

### GitHub repository

GitHub is used to maintain the source code, project documentation, and
version history.

> Add screenshots, a deployed Streamlit URL, a Power BI report link, and
> the repository URL here when they are ready to share.

## Project Structure

The architecture document describes the system components but does not
provide the exact repository directory tree. The following is a
**suggested organization**; adjust it to match the actual files in your
GitHub repository.

``` text
AttritionIQ/
│
├── data/
│   ├── raw/                  # Local sample/source files, if permitted
│   └── processed/            # Prepared datasets, if permitted
│
├── sql/
│   ├── create_raw_tables.sql
│   ├── clean_tables.sql
│   └── create_final_table.sql
│
├── notebooks/
│   └── exploratory_data_analysis.ipynb
│
├── src/
│   ├── data_processing.py
│   ├── feature_engineering.py
│   └── model_training.py
│
├── app/
│   └── app.py                # Streamlit application
│
├── powerbi/
│   └── README.md             # Power BI report notes / screenshots
│
├── models/                   # Saved model artifacts, if used
│
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## Setup and Installation

The commands below provide a general local Python setup. Adapt the
filenames and entry points to match the actual repository.

### Prerequisites

-   Python installed.
-   Git installed.
-   Access to an AWS account and the project S3 bucket.
-   Access to a Snowflake account, database, schema, and warehouse.
-   Power BI Desktop, if you want to open or edit the BI report.

### 1. Clone the repository

``` bash
git clone https://github.com/<YOUR_GITHUB_USERNAME>/<YOUR_REPOSITORY_NAME>.git
cd <YOUR_REPOSITORY_NAME>
```

Replace the placeholders with the actual repository URL and folder name.

### 2. Create a virtual environment

**Windows:**

``` bash
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux:**

``` bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

If the repository contains a `requirements.txt` file:

``` bash
pip install -r requirements.txt
```

The architecture identifies these Python packages and tools:

``` text
pandas
scikit-learn
imbalanced-learn
streamlit
plotly
```

Install AWS and Snowflake Python connectors only if the implementation
imports and uses them. Keep the dependency list aligned with the actual
code.

## Configuration

The project design specifies that AWS and Snowflake credentials are
stored in a local `.env` file and must not be committed to GitHub.

Create a local `.env` file using the variable names expected by your
application. For example:

``` env
# AWS configuration
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
AWS_DEFAULT_REGION=your_aws_region
S3_BUCKET_NAME=your_bucket_name

# Snowflake configuration
SNOWFLAKE_ACCOUNT=your_account_identifier
SNOWFLAKE_USER=your_username
SNOWFLAKE_PASSWORD=your_password
SNOWFLAKE_WAREHOUSE=your_warehouse
SNOWFLAKE_DATABASE=your_database
SNOWFLAKE_SCHEMA=your_schema
```

These are illustrative variable names. Your Python code and Snowflake
connection configuration must use matching names. Do not put real
credentials in this README, source code, screenshots, or Git commits.

## Running the Project

The exact execution commands depend on the filenames and entry points in
the repository. A typical sequence is:

1.  Configure AWS and Snowflake access.
2.  Upload the source files to the configured S3 bucket.
3.  Load the files into Snowflake raw tables.
4.  Run the SQL transformations to create clean tables.
5.  Build or refresh `hr_attrition_final`.
6.  Run the Python EDA and model-training workflow.
7.  Start the Streamlit application.

If the Streamlit entry-point file is `app.py`, run:

``` bash
streamlit run app.py
```

If the application is inside an `app/` directory, use the actual path,
for example:

``` bash
streamlit run app/app.py
```

Open the local URL printed by Streamlit in your browser.

Power BI reporting can be opened separately using the report file
included in the repository, if one is provided.

## Security Practices

The project architecture documents the following security practices:

-   AWS access uses a read-only IAM policy (`AmazonS3ReadOnlyAccess`)
    for the configured S3 access.
-   AWS and Snowflake credentials are stored in a local `.env` file.
-   Credentials are never committed to GitHub.
-   `.gitignore` excludes `venv/`, `.env`, and `__pycache__/` from
    version control.

A suitable `.gitignore` baseline is:

``` gitignore
# Python
__pycache__/
*.py[cod]
venv/
.venv/

# Environment variables and secrets
.env

# Jupyter
.ipynb_checkpoints/

# OS/editor files
.DS_Store
.vscode/
```

If credentials have ever been committed, removing the file in a later
commit is not sufficient; rotate the exposed credentials.

## Design Decisions

### AWS S3 before Snowflake

S3 provides a durable raw-data layer that is independent of the
warehouse. Keeping the original source files in object storage supports
reuse and separates raw ingestion from downstream transformation.

### Snowflake as the data warehouse

Snowflake provides a central cloud data warehouse for raw, clean, and
final tables. It gives the project a clear layered data organization.

### Random Forest with SMOTE

The design selects Random Forest with SMOTE to address the class
imbalance associated with attrition data, where fewer employees may
leave than stay. Evaluation should consider minority-class performance
rather than relying on accuracy alone.

### Streamlit for the interactive application

Streamlit supports a Python-based interactive dashboard and prediction
demonstration. Plotly provides interactive visualizations.

### Power BI for executive reporting

Power BI provides a business-reporting layer alongside the Python-based
analysis and application, demonstrating both technical analysis and
business-facing visualization.

## Limitations and Notes

The supplied architecture document defines the technology stack, data
layers, high-level pipeline, and security approach. It does not specify:

-   The exact source dataset name, source URL, or record count.
-   The complete column list and data dictionary.
-   The exact SQL scripts, join keys, and transformation rules.
-   The Random Forest hyperparameters or selected model version.
-   The model's measured evaluation results.
-   The exact Streamlit pages, filters, and prediction input fields.
-   The Power BI report pages or published report URL.
-   The final repository folder structure.

These details should be added after checking the implementation. Avoid
publishing invented metrics, screenshots, links, or claims about
deployment.

## Future Enhancements

Potential next steps for the project include:

-   Add automated and repeatable data ingestion from S3.
-   Add data-quality checks for missing values, duplicates, and invalid
    records.
-   Document table schemas, primary keys, and SQL transformation logic.
-   Track model experiments and compare classification metrics.
-   Add model explainability to help interpret important attrition
    drivers.
-   Add monitoring for data changes and model performance.
-   Automate pipeline execution and dashboard refreshes.
-   Add tests for SQL transformations and Python preprocessing.
-   Document deployment steps for the Streamlit application.

## Author

**Sanket Abnave**

-   GitHub: [Project Live Link]([https://github.com/SanketAbnave](https://hr-attrition-analytics-dashboard-rxf5xcj56m6a6quq83a2vw.streamlit.app/))
-   LinkedIn: [Sanket
    Abnave](https://www.linkedin.com/in/sanket-abnave-3332381b5/)

------------------------------------------------------------------------

*AttritionIQ --- HR Workforce Analytics Pipeline*
