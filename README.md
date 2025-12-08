النسخة الإنجليزية
1. Project Overview

SmartCityProject is a simulation of a smart city that processes real-time data. It collects and analyzes information from various sensors such as traffic, energy, and utilities to monitor city performance and support faster decision-making.

2. Key Features

Real-time data streaming using Kafka.

Data processing and analytics with Spark Streaming.

Optional cloud deployment via AWS.

Local deployment using Docker for easy setup.

Outputs available through a Dashboard or Console Logs.

3. Architecture
Sensors → Kafka → Spark → Output (Dashboard / Console)
Zookeeper manages Kafka


Data flows from sensors to Kafka (message broker), then Spark processes the data in real-time. Results are displayed on a dashboard or in the console. Zookeeper ensures Kafka runs smoothly.

4. Requirements

Docker & Docker Compose

Python 3.x

Java (for Spark)

Internet connection (to download Docker images)

5. Setup & Run

Clone the repository:

git clone [Your GitHub Link]  
cd SmartCityProject


Start Docker services:

docker-compose up -d


Verify running containers:

docker ps


Open the Dashboard in your browser (if available) or check the Console logs.

6. Output

Dashboard: Graphs and tables showing city data.

Console Logs: Real-time processed data in the terminal.

7. Contribution & License

Contributions are welcome via Issues or Pull Requests.

License: [Specify your license]
