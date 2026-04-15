# 🚀 Real-Time Data Streaming Pipeline

This repository presents a complete **real-time data engineering pipeline** designed to ingest, stream, process, and store data continuously. The system is built using modern distributed technologies and is fully containerized with Docker for easy deployment and scalability.

---

## 🎯 Overview

This project simulates a real-world streaming architecture:

- Data is fetched from an external API
- Sent to a streaming platform
- Processed in real time
- Stored in a distributed database

The workflow is automated and orchestrated to run seamlessly.

---

## 🧩 Architecture Summary

The pipeline follows these main steps:

1. Retrieve live user data from an API
2. Publish data into a streaming system
3. Process the stream in real time
4. Store processed results for downstream usage

---

## 📌 Main Components

### 🔹 Data Source
- Uses the **randomuser API** to generate dynamic user data

### 🔹 Workflow Orchestration
- **Apache Airflow** schedules and automates tasks
- Handles ingestion and publishing workflows

### 🔹 Streaming Layer
- **Apache Kafka** (with Zookeeper) manages real-time data streams

### 🔹 Processing Engine
- **Apache Spark Structured Streaming** processes incoming data
- Applies transformations in real time

### 🔹 Storage Layer
- **Apache Cassandra** stores processed data in a distributed NoSQL database

---

## 📂 Project Structure

```
.
├── dags/
│   └── kafka_stream.py        # Airflow DAG for ingestion & streaming
├── script/
│   └── entrypoint.sh          # Airflow initialization script
├── spark_stream.py            # Spark streaming job
├── docker-compose.yaml        # Container orchestration
├── requirements.txt           # Python dependencies
└── README.md                  # Project documentation
```

---

## ⚙️ Setup Instructions

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd <project-folder>
```

---

### 2. Start services with Docker

Initialize Airflow:

```bash
docker compose up airflow-init
```

Start all containers:

```bash
docker compose up -d
```

---

### 3. Run the Spark Streaming job

Copy required files to the Spark container:

```bash
docker cp dependencies.zip spark-master:/dependencies.zip
docker cp spark_stream.py spark-master:/spark_stream.py
```

Submit the Spark job:

```bash
docker exec -it spark-master spark-submit \
  --packages com.datastax.spark:spark-cassandra-connector_2.12:3.5.1,org.apache.spark:spark-sql-kafka-0-10_2.12:3.5.1 \
  --py-files /dependencies.zip \
  /spark_stream.py
```

---

## 🔍 Monitoring & Validation

### 📊 Airflow UI
- URL: http://localhost:8080  
- Credentials: `admin / admin`  
- Activate the DAG to start ingestion

---

### 📡 Kafka UI
- URL: http://localhost:8085  
- Monitor topics and real-time messages

---

### 🗄 Cassandra

Connect using:

```bash
docker exec -it cassandra cqlsh -u cassandra -p cassandra localhost 9042
```

Run queries:

```sql
DESCRIBE KEYSPACES;
SELECT * FROM spark_streaming.created_users;
SELECT COUNT(*) FROM spark_streaming.created_users;
```

---

## 🛠 Tech Stack

- Python  
- Apache Airflow  
- Apache Kafka  
- Apache Zookeeper  
- Apache Spark (Structured Streaming)  
- Apache Cassandra  
- PostgreSQL  
- Docker  

---

## 💡 Key Takeaways

- Demonstrates a complete real-time streaming pipeline
- Combines orchestration, streaming, and distributed storage
- Fully containerized for reproducibility
- Designed with scalability in mind

---

## 📌 Notes

- Ensure Docker is properly installed before starting
- Monitor query performance and resource usage when scaling
- Adapt configurations depending on your machine capacity

