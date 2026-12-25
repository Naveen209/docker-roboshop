#Build
FROM maven:3.9-eclipse-temurin-8 AS builder
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline -B
COPY src ./src
RUN mvn clean package -DskipTests

#RUN
FROM eclipse-temurin:8-jre-alpine
WORKDIR /app
COPY --from=builder /app/target/shipping-1.0.jar /app/shipping.jar
EXPOSE 8080
ENV DB_HOST="mysql" \
    CART_ENDPOINT="cart:8080"
CMD ["java", "-jar", "/app/shipping.jar"]


