# E-Commerce Data Intelligence Platform

## Overview

The E-Commerce Data Intelligence Platform is a modern data engineering and analytics system designed to collect, process, transform, and analyze e-commerce data from multiple sources, including Amazon, Shopify, and Alibaba.

The platform helps businesses understand product performance, pricing trends, sales patterns, inventory movement, and market opportunities through automated data pipelines and interactive analytics.

The goal of this project is to build a production-style Data Engineering + Analytics SaaS platform that enables businesses to make data-driven decisions.



# Project Architecture

             Amazon API
                 |
             Shopify API
                 |
             Alibaba API
                 |
                 ↓
          Data Extraction Layer
                 |
                 ↓
          Apache Airflow Pipeline
                 |
    --------------------------------
    |                              |
    ↓                              ↓

    

#  Business Problem

E-commerce businesses collect huge amounts of data from different platforms but struggle to answer important questions:

- Which products generate the most revenue?
- Which products are trending?
- How do competitors price similar products?
- When should inventory be replenished?
- Which suppliers offer better margins?
- What products have growth potential?

This platform centralizes fragmented data and converts it into actionable business intelligence.


#  Features

## Data Collection

- Connect to multiple e-commerce platforms
- Automated API extraction
- Scheduled data ingestion
- Historical data tracking

Supported sources:

✅ Shopify  
✅ Amazon  
✅ Alibaba  


## Data Engineering Pipeline

- Automated ETL workflows using Apache Airflow
- Data extraction
- Data transformation
- Data loading
- Pipeline monitoring
- Error handling and retries

## Data Storage

### Raw Layer

Stores original API responses.

Example:
storage/raw/shopify/products.json
storage/raw/amazon/products.json

### Warehouse Layer

Cleaned analytical data stored in PostgreSQL.


# Data Warehouse Design

## Dimension Tables

### dim_products

Stores product information.
