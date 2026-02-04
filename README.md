# 🪙 AWS Bitcoin Data Pipeline Project

## 📘 Overview
This project demonstrates how to build an automated **ETL (Extract, Transform, Load)** data pipeline on **AWS** to fetch, process, and store real-time Bitcoin market data from the **CoinGecko API**.  
The pipeline is fully **serverless** and leverages AWS services like **Lambda**, **S3**, **EventBridge**, **Glue**, and **Athena** to ensure scalability and automation.

---

## 🚀 Project Architecture
**AWS Services Used:**
- **Amazon S3** – Central storage for raw and refined data.  
- **AWS Lambda** – Serverless compute for data extraction and transformation.  
- **Amazon EventBridge** – Automation via scheduled and event-based triggers.  
- **AWS Glue** – Data cataloging for schema management.  
- **Amazon Athena** – SQL-based querying and analysis of refined data.

---

## 🧩 Pipeline Workflow

### 1. Data Extraction (Lambda Function: `extractbtc`)
- Uses **CoinGecko API** to extract live Bitcoin market data.  
- Stores raw JSON files in:
  ```
  s3://bitcoindatapipelineproject/raw_layer/unprocessed_raw/
  ```
- AWS Lambda Layer was added to include dependencies:
  ```
  pycoingecko, pandas
  ```

### 2. Data Transformation (Lambda Function: `transformbtc`)
- Reads raw JSON data from S3.
- Cleans, transforms, and organizes it using **Pandas**.  
- Moves transformed files to:
  ```
  s3://bitcoindatapipelineproject/raw_layer/processed/
  ```
- Writes structured data to the refined layer:
  ```
  s3://bitcoindatapipelineproject/refined_layer/{market_data, meta_data}/
  ```

### 3. Automation and Triggers
- **EventBridge rule** runs `extractbtc` every **1 minute**.  
- **S3 event trigger** runs `transformbtc` automatically when new data arrives in `unprocessed_raw/`.

### 4. Data Cataloging (AWS Glue)
- Created two Glue Crawlers:
  - `btc-meta-crawler` for metadata.  
  - `btc-market-crawler` for market data.  
- Catalogs are used by Athena for structured querying.

### 5. Data Querying (Athena)
- Configured Athena Workgroup to store query results in S3.  
- Used SQL queries to analyze Bitcoin market data stored in the refined layer.

---

## ⚙️ Setup Instructions

1. **Set up AWS account** and enable billing alarm.  
2. **Create an S3 bucket**:
   ```
   bitcoindatapipelineproject/
   ├── raw_layer/
   │   ├── unprocessed_raw/
   │   └── processed/
   └── refined_layer/
       ├── market_data/
       └── meta_data/
   ```
3. **Create Lambda Functions:**
   - `extractbtc` for API extraction  
   - `transformbtc` for data processing  
4. **Add Lambda Layer** for external dependencies (pycoingecko, pandas).  
5. **Create EventBridge rules** and **S3 triggers** to automate the workflow.  
6. **Set up Glue Crawlers** and connect Athena for querying.

---

## 🧠 Technologies Used
- **Language:** Python  
- **Libraries:** `boto3`, `pandas`, `pycoingecko`, `json`, `datetime`, `os`  
- **AWS Services:** Lambda, S3, Glue, Athena, EventBridge  
- **Architecture:** Serverless Data Pipeline  

---

## 📁 Folder Structure
```
├── raw_layer/
│   ├── unprocessed_raw/
│   └── processed/
├── refined_layer/
│   ├── market_data/
│   └── meta_data/
├── lambda_functions/
│   ├── extractbtc/
│   └── transformbtc/
└── glue_crawlers/
```

---

## 📊 Future Improvements
- Add **Step Functions** for pipeline orchestration.  
- Integrate **CloudWatch Logs** for monitoring and alerting.  
- Use **Amazon QuickSight** for visual dashboards.  
- Extend to multiple cryptocurrencies (ETH, LTC, etc.).  

---

## 👩‍💻 Author
**Youmna Abdelshafey**  
📍 Willow Grove, PA  
📧 Youmnaahussein@gmail.com
