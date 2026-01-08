# Healthcare Analytics Project

An end-to-end data analytics project demonstrating the complete data pipeline from raw data acquisition through to interactive business intelligence dashboards. This project showcases proficiency across multiple tools and technologies commonly used in data analytics roles.

## Technologies Used

| Stage                 | Tool                         | Purpose                                                     |
| --------------------- | ---------------------------- | ----------------------------------------------------------- |
| Data Acquisition      | Excel                        | Initial data exploration and validation                     |
| Data Cleaning         | Python (Pandas, NumPy)       | Data wrangling, missing value handling, feature engineering |
| Data Visualization    | Python (Matplotlib, Seaborn) | Exploratory data analysis and statistical visualizations    |
| Database              | MySQL                        | Data storage, star schema design, SQL views                 |
| Business Intelligence | Power BI                     | Interactive dashboards and KPI reporting                    |

## Data Source

This project uses the **Medicare Inpatient Hospitals - by Provider and Service** dataset from the Centers for Medicare and Medicaid Services (CMS).

- **Source:** CMS.gov - Medicare Provider Utilization and Payment Data
- **Dataset:** Inpatient Prospective Payment System (IPPS) Provider Summary
- **URL:** https://data.cms.gov/provider-summary-by-type-of-service/medicare-inpatient-hospitals/medicare-inpatient-hospitals-by-provider-and-service
- **Description:** Contains information on hospital discharges, covered charges, and Medicare payments for inpatient stays, aggregated by provider and diagnosis-related group (DRG)

The dataset includes:

- Provider information (name, address, state)
- Beneficiary demographics (age groups, gender, race)
- Financial metrics (charges, payments, Medicare reimbursements)
- Chronic condition prevalence rates
- Utilization statistics (discharges, covered days)

## Project Structure

```
HealthCare_Analytics_Project/
|-- 01_raw_data/           # Source data files
|   |-- raw_data.CSV       # Original Medicare dataset
|   |-- *.pdf              # Data documentation
|-- 02_notebooks/          # Jupyter notebooks for analysis
|   |-- 1_data_cleaning.ipynb  # Main data cleaning and processing notebook
|-- 03_processed_data/     # Cleaned and transformed data
|   |-- healthcare_cleaned.csv
|-- 04_images/             # Visualizations and charts
|-- 05_ BI_Dashboards/     # Power BI dashboard files
|-- .env                   # Environment variables (not tracked)
|-- .env.example           # Template for environment variables
|-- .gitignore             # Git ignore rules
|-- requirements.txt       # Python dependencies
|-- README.md              # This file
```

## End-to-End Pipeline

### Stage 1: Data Acquisition and Exploration (Excel)

- Downloaded raw Medicare provider data from CMS
- Performed initial data exploration and field validation
- Identified data quality issues and missing values

### Stage 2: Data Cleaning and Transformation (Python)

The Jupyter notebook performs comprehensive data cleaning:

- Missing value analysis and imputation for 16+ columns
- Data type validation and conversion
- Demographic validation (age groups, gender counts)
- Financial data validation (payments, charges)
- Chronic condition processing (20+ indicators)
- Feature engineering and derived metrics

### Stage 3: Database Design and SQL (MySQL)

Cleaned data exported to MySQL with proper database design:

- **Denormalized Table:** Single flat table for quick ad-hoc analysis
- **Star Schema:** Dimension tables (providers, geography, risk categories) and fact tables (financials, beneficiaries, utilization)
- **SQL Views:** Pre-aggregated views optimized for dashboard performance

### Stage 4: Business Intelligence (Power BI)

Interactive dashboards connected to MySQL:

- Executive summary with key performance indicators
- Geographic analysis by state and urban/rural classification
- Financial performance metrics
- Risk stratification analysis
- Chronic condition prevalence tracking

## Getting Started

### Prerequisites

- Python 3.8+
- Jupyter Notebook or VS Code with Jupyter extension
- MySQL Server
- Power BI Desktop

### Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd HealthCare_Analytics_Project
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv

   # Windows
   .venv\Scripts\activate

   # macOS/Linux
   source .venv/bin/activate
   ```

3. Install required packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Set up environment variables:

   ```bash
   # Copy the example file
   cp .env.example .env

   # Edit .env with your MySQL credentials
   ```

## Configuration

### Environment Variables

Create a `.env` file in the project root:

```env
MYSQL_HOST=localhost
MYSQL_USER=your_username
MYSQL_PASSWORD=your_password
MYSQL_DATABASE=healthcare_analytics
```

Note: The `.env` file is excluded from version control for security.

## Key Analytical Features

- Data quality validation and cleaning pipeline
- Handling of suppressed demographic data (privacy compliance)
- Chronic condition prevalence analysis (20+ conditions)
- Risk stratification and patient categorization
- Medicare payment and reimbursement analysis
- Geographic and urban/rural classification analysis

## Power BI Connection

1. Open Power BI Desktop
2. Click Get Data and select MySQL database
3. Enter connection details from your `.env` file
4. Select tables/views:
   - `healthcare_analytics_flat` for simple analysis
   - Dimension and fact tables for star schema
   - Pre-built views for optimized dashboard queries

## Security

- Database credentials stored in `.env` (not tracked by git)
- Sensitive files excluded via `.gitignore`
- Environment variables used for all configuration

## License

This project is for educational and portfolio demonstration purposes.
