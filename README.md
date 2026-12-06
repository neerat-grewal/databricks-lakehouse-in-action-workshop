# databricks-lakehouse-in-action-workshop

# Databricks SQL in Action: Intelligent Data Warehousing, Analytics & BI

Hands-on workshop lab completed through **Databricks**, exploring end-to-end data warehousing, governance, AI-assisted analytics, business intelligence, and workflow orchestration using **Databricks SQL** and **Unity Catalog**.

## 📋 Project Overview

Using an airline, airport, and flight operations dataset (`airports.csv`, `flights.csv`, `lookupcodes.csv` hosted in Unity Catalog Volumes), this project implements a full **Medallion Lakehouse Architecture** (Bronze, Silver, Gold) and layers AI-powered analytics, interactive dashboards, natural-language querying, and automated orchestration on top of governed data assets.

### Architecture & Workflow
1. **Compute & Governance Setup:** Configured a Serverless SQL Warehouse and established a Unity Catalog hierarchy (`Catalog` → `Schema` → `Volume`).
2. **Bronze Layer (Ingestion):** Built incremental **Streaming Tables** using `STREAM read_files()` to ingest raw CSV files from Unity Catalog Volumes.
3. **Silver Layer (Cleansing & Modeling):** Created **Materialized Views** (`airports_silver_mv`, `flights_silver_mv`, `lookupcodes_silver_mv`) to filter null values, standardize columns, and enforce data modeling with `PRIMARY KEY` and `FOREIGN KEY` constraints.
4. **Gold Layer (Aggregation):** Built business-ready aggregated Materialized Views (`airports_by_city_mv`).
5. **AI & Metadata Governance:**
   - Applied built-in **AI Functions** (`ai_classify`) with Databricks Assistant to categorize airline carriers via SQL.
   - Generated AI-powered table and column descriptions and inspected Entity Relationship Diagrams (ERDs) and Data Lineage in Catalog Explorer.
6. **BI Dashboard, Genie & Alerting:**
   - Built and exported an interactive **AI/BI Dashboard** (`Flight Data Dashboard.lvdash.json`) featuring visualizations for flight delays by carrier, delays by day of week, arrival delay breakdowns, and dynamic Year/Month/Date filters.
   - Configured an **AI/BI Genie Space** for natural-language self-service analytics, complete with join instructions and accuracy benchmarks.
   - Set up automated SQL threshold **Alerts** for Atlanta (`ATL`) flight delays.
7. **Orchestration:** Automated ingestion, view refreshes, alerting, and dashboard updates using **Lakeflow Jobs**.

---

## 🛠️ Tech Stack & Databricks Features
* **Platform:** Databricks Data Intelligence Platform (Databricks SQL)
* **Data Governance:** Unity Catalog (Catalogs, Schemas, Volumes, RBAC Permissions, Data Lineage, ERDs)
* **Data Engineering:** Streaming Tables, Materialized Views, Medallion Architecture
* **AI & BI:** Databricks AI Functions (`ai_classify`), Databricks Assistant, AI/BI Dashboards (`.lvdash.json`), AI/BI Genie
* **Orchestration & Monitoring:** Lakeflow Jobs, SQL Alerts, Query History & Query Profiler

---

## 📂 Repository Contents
* `Databricks_SQL_Workshop_Guide.ipynb` — Step-by-step lab guide covering Unity Catalog setup, Medallion SQL pipelines, AI functions, Genie, and Lakeflow orchestration.
* `Flight_Data_Dashboard.lvdash.json` — Exported Databricks AI/BI Dashboard definition built on the Silver and Gold materialized views.

---

## 🚀 How to Import the Dashboard in Databricks
1. In your Databricks workspace, navigate to **Dashboards** in the left sidebar.
2. Click **Create dashboard** (or the dropdown next to it) and select **Import dashboard from file**.
3. Upload `Flight_Data_Dashboard.lvdash.json` and map the datasets (`airports_silver_mv`, `flights_silver_mv`, `lookupcodes_silver_mv`, `airports_by_city_mv`) to your target Unity Catalog schema and SQL Warehouse.

---

## 🙏 Acknowledgments
Workshop materials and lab exercises based on the **Databricks SQL in Action** hands-on lab.
