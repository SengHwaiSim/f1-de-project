# 🏎️ F1 Data Engineering Project

This project builds an end-to-end data pipeline using real Formula 1 data
(FastF1 API), Apache Kafka, Apache Spark, and Grafana.

## 🚀 Tech Stack
- Python + FastF1 API
- Apache Kafka (Streaming)
- Apache Spark (Batch + Transform)
- Delta Lake (Bronze → Silver → Gold architecture)
- Docker Compose
- Grafana (Dashboards)

## 📁 Project Structure
(Explain your folders here — I will auto-fill for you if needed)

## 📊 Data Flow

FastF1 → Raw → Bronze → Silver → Gold → Spark → Grafana

## 🧪 How to Run
1. Start Docker:

docker compose up -d

2. Run extraction:

python src/extract/fetch_session.py

3. Load into Spark:

spark-submit scripts/run_job.py

## 📓 Notebooks
All exploration notebooks are in `notebooks/`.

## 📝 License
MIT or your choice.
