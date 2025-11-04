# Swiggy-Data-Warehouse-on-Snowflake-End-to-End-ELT-Analytics-Platform
This project demonstrates an end-to-end data warehouse and analytics solution built entirely using Snowflake’s web interface (Snowsight).

## 📖 Project Overview
This project demonstrates an **end-to-end data warehouse and analytics solution** built entirely using **Snowflake’s web interface (Snowsight)**.  
It simulates the real-world **data ecosystem of Swiggy**, showcasing how an analytics engineering workflow can be developed from **raw ingestion to business insights** using only **Snowflake-native features** — no external IDEs or tools.

Designed to reflect the standards and expectations of a **Data Analytics Engineer**, this project highlights **data modeling, ELT transformations, performance optimization, and business KPI reporting**.

---

## 🏗️ Architecture Overview

### **High-Level Data Flow**

CSV Files → Snowflake Stage → Clean Schema → Consumption Schema → Snowsight Dashboard

### **Layered Data Architecture**
| Layer | Description | Schema |
|-------|--------------|--------|
| 🧱 **Stage Layer** | Raw data ingested directly from CSV files into Snowflake internal stages. | `STAGE_SCHEMA` |
| 🧹 **Clean Layer** | Cleansed, standardized, and type-corrected data. Streams track incremental changes. | `CLEAN_SCHEMA` |
| 🌟 **Consumption Layer** | Analytical data models: fact and dimension tables optimized for business reporting. | `CONSUMPTION_SCHEMA` |

---

## ⚙️ Technologies & Tools Used

| Category | Tools / Technologies |
|-----------|----------------------|
| ☁️ **Cloud Platform** | Snowflake (Enterprise Trial on AWS) |
| 🧠 **Transformation Logic** | SQL-based ELT (Extract → Load → Transform) |
| 🔁 **Automation** | Streams, Tasks, Stored Procedures |
| 🧩 **Data Modeling** | Star Schema, SCD Type-2 |
| 📊 **Visualization** | Snowflake Snowsight Dashboards |
| 🧾 **Data Format** | CSV |
| 📈 **Analytics Domain** | Food Delivery Business (Swiggy) |

---

## 🧱 Data Architecture & Modeling

### **Dimensional Model (Star Schema)**

**Dimensions:**
- `CUSTOMER_ADDRESS_DIM`
- `CUSTOMER_DIM`
- `DATE_DIM`
- `DELIVERY_AGENT_DIM`
- `MENU_DIM`
- `RESTAURANT_DIM`
- `RESTAURANT_LOCATION_DIM`

**Fact Table:**
- `ORDER_ITEM_FACT`

🪐 The **fact_order_item** table connects all dimension tables, forming a classic **star schema**.  
This model enables fast analytical queries, easy drill-downs, and a single source of truth for KPIs.

---


## 🔄 ELT Pipeline Workflow

### 1️⃣ **Data Ingestion**
- CSV data loaded into **internal Snowflake stages**.
- Data copied into **Stage Layer tables** using `COPY INTO` commands.

### 2️⃣ **Data Cleansing**
- Invalid, null, and duplicate records handled.
- Standardization of data types, country codes, and formats.
- Streams track incremental changes for delta updates.

### 3️⃣ **Transformation & Enrichment**
- Merges applied to propagate deltas from stage → clean → consumption.
- **SCD Type-2** applied to maintain historical changes in dimension tables.
- Derived metrics (e.g., `order_total`, `avg_order_value`) calculated for analytics.

### 4️⃣ **Data Modeling**
- Creation of **Fact** and **Dimension** tables in the Consumption Schema.
- Relationship validation and referential integrity checks performed.

### 5️⃣ **Visualization**
- Analytical views created for key KPIs.
- Snowsight Dashboards configured to display business insights interactively.

---

## 🧩 Snowflake Features Leveraged

| Feature | Purpose |
|----------|----------|
| 🧱 **Internal Stages** | For secure CSV ingestion |
| 📥 **COPY Command** | Efficient bulk loading of data |
| 🔄 **Streams** | Track changes in tables for incremental loading |
| ⚙️ **Tasks** | Schedule and automate pipeline execution |
| 🧮 **Stored Procedures** | Encapsulate complex transformation logic |
| 🌟 **Views** | Enable business-friendly analytics presentation |
| 📊 **Snowsight Dashboards** | Create KPI dashboards directly in Snowflake |

---

## 📂 Repository Structure

## 🙏 Acknowledgement

Inspired by Data Engineering Simplified (YouTube) and guided by the principles of structured analytics, this project serves as a professional demonstration of data engineering and analytical design using Snowflake.

## 👨‍💻 Author

Dinesh Kumar Verma