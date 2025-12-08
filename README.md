SmartCityProject is a real-time data processing simulation of a smart city. It collects and analyzes data from various sensors such as traffic, energy, and utilities to monitor city performance and provide insights for better decision-making.

The project features:

Real-time data streaming using Kafka.

Data processing and analytics using Spark Streaming.

Optional deployment on AWS for cloud-based processing.

Local deployment using Docker for easy setup.

Output available via Dashboard or Console Logs.

Architecture:
Sensors → Kafka → Spark → Output (Dashboard / Console)
Zookeeper manages Kafka

Requirements:

Docker & Docker Compose

Python 3.x

Java (for Spark)

Internet connection (for downloading Docker images)
