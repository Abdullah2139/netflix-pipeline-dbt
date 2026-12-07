# End-to-End Data Engineering Pipeline | AWS S3, Snowflake & dbt

## Project Overview

This project demonstrates an end-to-end cloud-based ELT pipeline using the MovieLens 20M dataset, Amazon S3, Snowflake, and dbt Core.

The pipeline stores raw CSV files in Amazon S3, loads them into Snowflake, and uses dbt to organize SQL transformations into staging and downstream layers for analytics.

## Architecture

![Project Architecture](dbt_project_architecture.jpeg)

### Data Flow

1. **Source – MovieLens 20M:** MovieLens CSV files are used as the source data.
2. **Extract & Load – Amazon S3:** Raw dataset files are stored in an S3 bucket.
3. **Raw Layer – Snowflake:** Snowflake Storage Integration and an external stage provide access to S3 files. `COPY INTO` loads the CSV data into raw tables.
4. **Transform – dbt Core:** dbt manages modular SQL transformations, model dependencies, and data tests across the staging and downstream layers.
5. **Analytics:** The architecture is designed to make transformed data available to BI tools such as Power BI, Tableau, or Looker Studio.

## Dataset

**MovieLens 20M Dataset – GroupLens Research**

Dataset information: https://files.grouplens.org/datasets/movielens/ml-20m-README.html

The dataset includes movie information, user ratings, genres, tags, and related metadata.

## Technology Stack

| Technology | Role |
|---|---|
| Amazon S3 | Cloud storage for raw CSV files |
| AWS IAM | Role and access configuration |
| Snowflake Storage Integration | Secure access between Snowflake and S3 |
| Snowflake External Stage | References files in S3 |
| Snowflake `COPY INTO` | Loads staged files into Snowflake tables |
| Snowflake | Cloud data warehouse and raw data layer |
| dbt Core | SQL transformations, model dependencies, and testing |
| SQL | Data transformation and querying |
| Python | Supporting data engineering workflows |
| Power BI / Tableau / Looker Studio | Intended downstream analytics layer |

## Pipeline Details

### 1. Data Extraction and Storage – Amazon S3

- Download the MovieLens 20M dataset.
- Store the raw CSV files in an Amazon S3 bucket.
- Use S3 as the cloud storage layer for source data.

### 2. Raw Data Loading – Snowflake

- Configure an AWS IAM role and Snowflake Storage Integration.
- Define the permitted S3 locations.
- Create a Snowflake external stage pointing to the S3 bucket.
- Define CSV file formats to parse the source files.
- Load data into Snowflake raw tables using `COPY INTO`.

### 3. Data Transformation – dbt Core

- Configure dbt Core with the Snowflake adapter.
- Define SQL models to transform the raw data.
- Organize transformations into staging and downstream development/serving layers.
- Use dbt tests to validate data quality.
- Execute models and their dependencies through dbt.

### 4. Analytics Layer

The architecture is intended to expose transformed, analytics-ready data to BI tools such as Power BI, Tableau, and Looker Studio. These tools should be described as implemented integrations only if they have actually been connected.

## Getting Started

### Prerequisites

- Python 3.12
- An AWS account with the required S3 and IAM permissions
- A Snowflake account
- dbt Core with the `dbt-snowflake` adapter

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_PROJECT_DIRECTORY>
```

### 2. Create and activate a virtual environment (Windows PowerShell)

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 3. Install the dbt Snowflake adapter

```powershell
python -m pip install dbt-snowflake==1.9.0
```

### 4. Configure the Snowflake profile

Configure your connection in the dbt `profiles.yml` file. Keep passwords, private keys, AWS credentials, and other secrets out of version control. Do not commit credentials to GitHub.

### 5. Run dbt

Run these commands from the directory containing `dbt_project.yml`:

```bash
dbt debug
dbt run
dbt test
```

To run one model:

```bash
dbt run --select fct_ratings
```

## Repository Structure

```text
netflix/
├── dbt_project.yml
├── models/
│   ├── staging/
│   └── mart/
│   └── dim/
│   └── fct/
├── snapshots/
├── tests/
├── docs/
├── README.md
└── .gitignore
```

## Key Learning Outcomes

- Designing an end-to-end ELT pipeline.
- Storing raw datasets in Amazon S3.
- Configuring secure AWS-to-Snowflake access.
- Loading CSV data into Snowflake using external stages and `COPY INTO`.
- Building modular SQL transformations with dbt.
- Organizing data into layers.
- Applying dbt tests to validate transformed data.

## Author

**Abdullah Khan**  

- **LinkedIn:** https://www.linkedin.com/in/abdullahkhan5939/
- **GitHub:** https://github.com/Abdullah2139
- **Portfolio:** https://iabdullahkhan.me
