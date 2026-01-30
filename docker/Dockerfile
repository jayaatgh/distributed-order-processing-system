
FROM openjdk:17-jdk-slim
WORKDIR /app
COPY target/order-processing.jar app.jar
ENTRYPOINT ["java","-jar","app.jar"]
