# 📊 Databricks Data Modeling – Medallion Architecture & Star Schema

## 🌟 Project Overview

This project demonstrates end-to-end data modeling using Databricks Free Edition.
It follows the Medallion Architecture (Bronze → Silver → Gold) to mimic a real-world data engineering workflow and concludes with a Star Schema for analytics.

The goal is to show how raw data is ingested, transformed, and structured for downstream analytics and reporting.

## 🏗️ Architecture

The project implements a three-layer Medallion Architecture:

![Medallion_Architecture](./Images/Medallion%20Architecture.png)

- Source Layer – Creation of the initial raw dataset as the starting point.

- Bronze Layer – Ingestion of raw data into Databricks, preserving the original structure.

- Silver Layer – Cleaning and transformation of data, including operations like converting column names to uppercase to simulate real-world standardization.

- Gold Layer – Final modeling of the data into a Star Schema for downstream analytics and reporting.

## 🖼️ Schema Diagram

The following diagram illustrates the Star Schema built in the Gold layer:

![Star_Schema](./Images/Star%20Schema.png)

- Fact Table: fact_sales (central sales data for analytics)

Dimension Tables:

- dim_sales

- dim_customer

- dim_products

- dim_payments

- dim_regions

⚙️ Tech Stack

- Databricks Free Edition for workspace, cluster, and notebook management

- Delta Lake for ACID-compliant, scalable data storage

- Databricks SQL and Spark SQL for data transformations and modeling

## 📂 Repository Structure

databricks-data-modelling/
│
├─ Notebooks/
│ ├─ Source.ipynb # Source dataset creation
│ ├─ Bronze.ipynb # Bronze layer ingestion
│ ├─ Silver.ipynb # Silver layer transformations
│ └─ Gold.ipynb # Gold layer Star Schema creation
│
└─ README.md # Project documentation

## 🚀 How to Run This Project

To run this project on your own Databricks workspace:

- Create a Free Databricks Account

- Create a catalog named datamodelling.

- Inside it, create three schemas: bronze, silver, and gold.

- Upload the provided notebooks into a workspace folder (e.g., DataModelling).

- Run Sequentially:

- Execute the notebooks in order: Source → Bronze → Silver → Gold.

## 💡 Key Features

✅ Hands-on Data Engineering: Showcases how to implement a Medallion Architecture in Databricks.

✅ Data Transformation: Demonstrates column transformations (e.g., uppercase standardization).

✅ Data Modeling: Builds a Star Schema for analytics-ready reporting.

## 🏷️ Keywords

Databricks • Data Engineering • Data Modeling • Delta Lake • Medallion Architecture • Star Schema • Big Data

## 💡 Credits:

This Project was created as part of a hands-on Data Modelling tutorial by Ansh Lamba (https://youtu.be/K7C1sWKQU-o?si=Qi0-zbEMu1r6EaE0).
