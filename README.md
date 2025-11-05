# 💎 Swiggy-Data-Warehouse-on-Snowflake-End-to-End-ELT-Analytics-Platform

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

```
Swiggy-Data-Warehouse-on-Snowflake-End-to-End-ELT-Analytics-Platform/
│
├── dataset/
│
├── docs/
│
├── README.md                       // Project overview, architecture, and documentation.
│
└── scripts/
    ├── 01 Create DB + Schema.sql      // ELT script for creating Database and Schema
    ├── 02 Location Entity.sql        // ELT script for Location data.
    ├── 03_Restaurant_Entity.sql      // ELT script for Restaurant data.
    ├── 04 Customer Entity.sql        // ELT script for Customer data.
    ├── 05 Customer Address Entity .sql // ELT script for Customer Address data.
    ├── 06 Menu Entity.sql            // ELT script for Menu data.
    ├── 07 Delivery Agent Entity.sql  // ELT script for Delivery Agent data.
    ├── 08_Delivery_Entity.sql        // ELT script for Delivery data.
    ├── 09 Orders Entity.sql          // ELT script for Order data.
    ├── 10 Order Item Entity.sql      // ELT script for Order Item data.
    ├── 12 Order Item Fact.sql        // Script to build the final Order Item fact table.
    ├── 13 KPI Vies.sql               // Script to build KPI views.
    └── Swiggy_streamlit_dashoard.py  // Python code for the Streamlit visualization dashboard.

```

## 🙏 Acknowledgement

Inspired by Data Engineering Simplified (YouTube) and guided by the principles of structured analytics, this project serves as a professional demonstration of data engineering and analytical design using Snowflake.

## 👨‍💻 Author

Dinesh Kumar Verma
