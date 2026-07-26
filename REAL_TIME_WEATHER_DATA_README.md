# Project Documentation: The Weather Data Aggregator

This document provides an overview and implementation guide for the **Weather Data Aggregator** pipeline built in Apache NiFi. This project demonstrates a complete ETL (Extract, Transform, Load) process, moving data from a public REST API to a structured relational database.

## 🚀 Project Goal
The objective of this pipeline is to ingest real-time weather data for specific cities, filter the results based on temperature logic, and store the cleaned data into a PostgreSQL database for reporting.

---

## 🗺 Pipeline Architecture
The data flows through the following sequence of processors:

**`InvokeHTTP`** $\rightarrow$ **`EvaluateJsonPath`** $\rightarrow$ **`UpdateAttribute`** $\rightarrow$ **`AttributesToJSON`** $\rightarrow$ **`ConvertRecord`** $\rightarrow$ **`RouteOnAttribute`** $\rightarrow$ **`PutDatabaseRecord`**

---

## 🛠 Processor Configuration Details

### 1. Ingestion Stage
*   **`InvokeHTTP`**: 
    *   **Purpose**: Fetches real-time weather data from the OpenWeatherMap API via a `GET` request.
    *   **Key Setting**: Configured with the API URL and unique API Key.

### 2. Extraction Stage
*   **`EvaluateJsonPath`**: 
    *   **Purpose**: Parses the JSON response from the API.
    *   **Logic**: Extracts specific fields (e.g., City Name, Temperature, Humidity) and saves them as FlowFile attributes.

### 3. Metadata & Formatting Stage
*   **`UpdateAttribute`**: 
    *   **Purpose**: Manages file naming and metadata.
    *   **Logic**: Sets the `filename` attribute to `${city}.csv` to ensure each city has its own unique file.
*   **`AttributesToJSON`**: 
    *   **Purpose**: Converts the extracted attributes back into a clean, minimized JSON content body.
*   **`ConvertRecord`**: 
    *   **Purpose**: Translates the data format.
    *   **Logic**: Uses a `JsonTreeReader` and `CSVRecordSetWriter` to convert JSON data into CSV format.

### 4. Filtering & Loading Stage
*   **`RouteOnAttribute`**: 
    *   **Purpose**: Implements business logic (Filtering).
    *   **Logic**: Routes data based on temperature (e.g., `${temp:gt(0)}`) to separate "warm" and "cold" weather streams.
*   **`PutDatabaseRecord`**: 
    *   **Purpose**: Loads the final records into a permanent store.
    *   **Configuration**: Uses a `DBCPConnectionPool` to connect to a PostgreSQL database and performs an `INSERT` into the `weather_data` table.

---

## 📝 Database Schema
To support this pipeline, the following table should be created in PostgreSQL:

```sql
CREATE TABLE weather_data (
    id SERIAL PRIMARY KEY, -- This is the Primary Key
    city VARCHAR(100),
    temp NUMERIC,
    humidity INTEGER,
    ingestion_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## 🔍 Key Learning Outcomes
*   **REST API Integration**: Handling HTTP requests and responses.
*   **JSON Transformation**: Using JsonPath for data extraction.
*   **Record-Oriented Processing**: Efficiently converting formats using Readers and Writers.
*   **Database Connectivity**: Managing connection pools and relational data insertion.
*   **Dynamic Routing**: Using NiFi Expression Language to filter data.
