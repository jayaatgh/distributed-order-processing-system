
# Distributed Order Processing System

## Tech Stack
- Java, Spring Boot
- Apache Kafka
- PostgreSQL
- Docker, AWS EKS

## Features
- Event-driven order processing
- Kafka-based messaging
- Transaction handling
- Cloud-ready deployment

## Run Locally

1. Start Kafka & PostgreSQL
2. Build project:
   mvn clean package
3. Run:
   java -jar target/order-processing.jar

## API

POST /api/orders
