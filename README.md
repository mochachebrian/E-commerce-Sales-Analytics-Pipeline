# E-commerce-Sales-Analytics-Pipeline

APIs/CSV Files
      │
      ▼
Apache Airflow
      │
      ▼
Raw Data (S3/MinIO)
      │
      ▼
dbt Transformations
      │
      ▼
PostgreSQL Data Warehouse
      │
      ▼
Power BI / Tableau

 Amazon API
                 |
             Shopify API
                 |
             Alibaba API
                 |
                 ↓
          Airflow Pipeline
                 |
        ------------------
        |                |
   Raw Storage       Data Quality
     (S3)            Checks
        |
        ↓
    PostgreSQL
   Data Warehouse
        |
        ↓
 Analytics Engine
        |
        ↓
 Web Application
