````markdown
# 🎵 Spotify ETL Pipeline on AWS

An end-to-end **AWS Data Engineering Project** that demonstrates how to build a serverless ETL pipeline using AWS services. The project ingests raw Spotify datasets into Amazon S3, transforms and joins them using AWS Glue ETL, catalogs the processed data with AWS Glue Crawler, queries it using Amazon Athena, and visualizes insights in Power BI.

---

## 📖 Project Overview

This project showcases a modern cloud-based ETL workflow by leveraging AWS's serverless ecosystem. It simulates a real-world data engineering pipeline where raw CSV datasets are processed, transformed, and analyzed to generate business insights.

### Workflow:
- Store raw Spotify datasets in Amazon S3.
- Transform and join datasets using AWS Glue ETL (PySpark).
- Store transformed data back into Amazon S3.
- Automatically discover schemas using AWS Glue Crawler.
- Create metadata tables in the AWS Glue Data Catalog.
- Query processed data using Amazon Athena.
- Connect Power BI to Athena for interactive dashboards and analytics.

---

## 🏗️ Architecture

```text
               Spotify CSV Dataset
                       │
                       ▼
              Amazon S3 (Raw Data)
                       │
                       ▼
            AWS Glue ETL (PySpark)
      • Data Cleaning
      • Data Transformation
      • Dataset Joins
                       │
                       ▼
          Amazon S3 (Processed Data)
                       │
                       ▼
              AWS Glue Crawler
                       │
                       ▼
            AWS Glue Data Catalog
                       │
                       ▼
               Amazon Athena
                       │
                       ▼
                  Power BI
                       │
                       ▼
        Interactive Dashboard & Insights
```

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Amazon S3 | Data Lake for raw and processed datasets |
| AWS Glue ETL | Data transformation using PySpark |
| AWS Glue Crawler | Automatic schema discovery |
| AWS Glue Data Catalog | Metadata management |
| Amazon Athena | Serverless SQL querying |
| Power BI | Dashboarding and visualization |
| PySpark | ETL transformations |
| SQL | Data analysis |

---

## 📂 Project Structure

```text
spotify-etl-pipeline/
│
├── datasets/
│   ├── artists.csv
│   ├── albums.csv
│   └── tracks.csv
│
├── glue-etl/
│   └── spotify_etl.py
│
├── athena/
│   └── sample_queries.sql
│
├── powerbi/
│   └── Spotify Dashboard.pbix
│
├── architecture/
│   └── architecture.png
│
├── images/
│   └── dashboard.png
│
└── README.md
```

---

## ⚙️ ETL Pipeline

### Step 1: Upload Dataset

Upload the Spotify CSV datasets to an Amazon S3 bucket.

```
s3://spotify-etl-project/raw/
    ├── artists.csv
    ├── albums.csv
    └── tracks.csv
```

---

### Step 2: Transform Data with AWS Glue ETL

The Glue ETL job performs the following tasks:

- Reads CSV datasets from Amazon S3
- Cleans missing values
- Removes duplicate records
- Converts data types
- Joins Artists, Albums, and Tracks datasets
- Selects relevant columns
- Writes transformed data back to Amazon S3

Example Join Flow:

```
Tracks
   │
   ├── album_id
   ▼
Albums
   │
   ├── artist_id
   ▼
Artists
```

Processed output:

```
s3://spotify-etl-project/processed/
```

---

### Step 3: AWS Glue Crawler

The Glue Crawler scans the processed S3 folder and automatically:

- Detects schema
- Identifies column data types
- Creates metadata tables
- Updates the Glue Data Catalog

Example:

```
Database:
spotify_db

Table:
spotify_processed
```

---

### Step 4: Query Using Amazon Athena

Athena queries the Glue Catalog tables directly without loading data into a database.

Example query:

```sql
SELECT
    artist_name,
    COUNT(*) AS total_tracks
FROM spotify_processed
GROUP BY artist_name
ORDER BY total_tracks DESC;
```

---

### Step 5: Visualize with Power BI

Power BI connects to Amazon Athena using the Amazon Athena ODBC Driver.

The dashboard provides insights such as:

- 🎤 Top Artists
- 💿 Most Popular Albums
- 🎵 Track Popularity
- 💃 Danceability Analysis
- ⚡ Energy Distribution
- 🔊 Loudness Trends
- 🔞 Explicit vs Non-Explicit Songs
- ⏱️ Track Duration Analysis

---

## 📊 Data Flow

```text
Spotify Dataset
       │
       ▼
Amazon S3 (Raw)
       │
       ▼
AWS Glue ETL
       │
       ▼
Amazon S3 (Processed)
       │
       ▼
AWS Glue Crawler
       │
       ▼
Glue Data Catalog
       │
       ▼
Amazon Athena
       │
       ▼
Power BI Dashboard
```

---

## ✨ Features

- Serverless ETL Pipeline
- Automated Data Cleaning & Transformation
- Multi-table Dataset Joins
- Metadata Management with Glue Catalog
- SQL Analytics using Amazon Athena
- Interactive Power BI Dashboard
- Scalable Cloud Architecture
- Cost-effective Analytics Solution

---

## 📊 Dashboard Insights

The dashboard answers key business questions, including:

- Which artists have the highest number of tracks?
- Which albums contain the most popular songs?
- How is track popularity distributed?
- What is the relationship between danceability and energy?
- What percentage of songs are explicit?
- What is the average duration of tracks?

---

## 🚀 How to Run

### 1. Upload the Dataset

Upload all Spotify CSV files to an Amazon S3 bucket.

---

### 2. Create an AWS Glue ETL Job

- Create a Glue ETL job.
- Upload the PySpark script.
- Configure the IAM role with access to S3 and Glue.
- Run the ETL job.

---

### 3. Run the AWS Glue Crawler

- Create a crawler targeting the processed S3 folder.
- Execute the crawler.
- Verify the tables in the Glue Data Catalog.

---

### 4. Query with Amazon Athena

- Open Athena.
- Select the Glue database.
- Execute SQL queries on the processed table.

---

### 5. Connect Power BI

- Install the Amazon Athena ODBC Driver.
- Configure an ODBC DSN.
- Connect Power BI to Athena.
- Import the processed data.
- Build dashboards and visualizations.

---

## 📚 Skills Demonstrated

- AWS S3
- AWS Glue ETL
- AWS Glue Crawlers
- AWS Glue Data Catalog
- Amazon Athena
- PySpark
- SQL
- ETL Pipeline Development
- Data Engineering
- Data Modeling
- Business Intelligence
- Power BI

---

## 🔮 Future Enhancements

- Automate the pipeline using AWS Step Functions or EventBridge.
- Trigger Glue jobs automatically when new files are uploaded to S3.
- Store processed data in Parquet format for faster Athena queries.
- Partition data to improve query performance.
- Add data quality validation checks.
- Integrate CI/CD using GitHub Actions or AWS CodePipeline.

---

## 👨‍💻 Author

**Nitesh Bhat**

**Data Engineer | Python | SQL | AWS | Spark | Airflow | Power BI**

---

⭐ If you found this project helpful, consider giving the repository a **Star** on GitHub!
````
