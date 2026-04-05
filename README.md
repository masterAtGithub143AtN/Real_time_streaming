# 🚀 Real-Time Data Streaming Pipeline using Kafka, Spark & Airflow

## 📌 Introduction

This project demonstrates how to build a real-time data streaming pipeline from data ingestion to processing and storage. It uses a combination of modern data engineering tools and is fully containerized using Docker for easy setup and execution.

---

## 🏗️ System Architecture

The pipeline is composed of the following components:

* **Data Source**: Random user data is fetched from the RandomUser API
* **Apache Airflow**: Orchestrates the workflow and triggers data ingestion tasks
* **Apache Kafka & Zookeeper**: Handles real-time data streaming between services
* **Apache Spark**: Processes streaming data using Structured Streaming
* **Cassandra**: Stores the processed data
* **PostgreSQL**: Used by Airflow as its metadata database

---

## 🔄 Data Flow

1. Airflow DAG fetches user data from the API
2. The data is formatted and sent to a Kafka topic (`users_created`)
3. Spark Streaming consumes data from Kafka
4. Processed data is written into Cassandra

---

## 📚 What You'll Learn

* Building data pipelines using Apache Airflow
* Streaming data using Apache Kafka
* Processing real-time data with Apache Spark
* Working with Cassandra for scalable storage
* Managing multi-service systems using Docker

---

## 🛠️ Technologies

* Apache Airflow
* Python
* Apache Kafka
* Apache Zookeeper
* Apache Spark
* Cassandra
* PostgreSQL
* Docker

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone <your-repo-link>
cd <your-project-folder>
```

### 2. Start all services

```bash
docker-compose up
```

### 3. Access Services

* Airflow UI → http://localhost:8080
* Kafka Control Center → http://localhost:9021
* Spark UI → http://localhost:9090

---

## 📂 Project Structure

```
.
├── airflow_dags/
├── airflow_entrypoint/
├── kafka_to_cassandra_stream.py
├── data_pipeline_stack.yml
├── pipeline_requirements.txt
```

---

## 🎯 Key Highlights

* End-to-end real-time streaming pipeline
* Automated ingestion using Airflow DAGs
* Kafka-based streaming architecture
* Spark Structured Streaming for processing
* Cassandra integration for storage
* Fully containerized using Docker

---

## 📌 Note

PostgreSQL is used internally by Airflow to store metadata such as DAG runs, task states, and logs. It is not part of the main data pipeline flow.
