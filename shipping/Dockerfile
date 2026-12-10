FROM maven:4.0.0-rc-7-eclipse-temurin-25-alpine AS builder
WORKDIR /app
COPY pom.xml ./
COPY src ./src
RUN mvn clean package 
RUN mv target/shipping.jar shipping.jar


FROM maven:4.0.0-rc-7-eclipse-temurin-25-alpine
WORKDIR /app
RUN addgroup -S roboshop && adduser -S bharath -G roboshop && \
    chown -R bharath:roboshop /app
COPY --from=builder /app/shipping.jar shipping.jar
ENV CART_ENDPOINT=cart:8080 \
    DB_HOST=mysql \
    DB_USER=shipping \
    DB_PASSWORD=RoboShop@1 
EXPOSE 8080
USER bharath
CMD ["java", "-jar", "shipping.jar"]

