FROM maven:3.10.2-eclipse-temurin-25 AS builder
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package
RUN mv target/shipping.jar shipping.jar

FROM eclipse-temurin:25-jre-alpine
EXPOSE 8080
WORKDIR /app
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop && \
    chown -R roboshop:roboshop /app
COPY --from=builder --chown=roboshop:roboshop /app/shipping.jar shipping.jar
USER roboshop
CMD ["java", "-jar", "shipping.jar"]


# FROM maven:3.10.2-eclipse-temurin-25
# WORKDIR /app
# EXPOSE 8080
# COPY pom.xml .
# COPY src ./src
# RUN mvn clean package
# RUN mv target/shipping.jar shipping.jar
# CMD ["java", "-jar", "shipping.jar"]