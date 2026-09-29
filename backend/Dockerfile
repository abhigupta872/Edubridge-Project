# Build Stage
FROM maven:3.9.6-eclipse-temurin-21-alpine AS build
WORKDIR /app
COPY pom.xml .
# Download dependencies offline to cache layer
RUN mvn dependency:go-offline -B || true
COPY src ./src
RUN mvn package -DskipTests

# Run Stage
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=build /app/target/edubridge-backend-0.0.1-SNAPSHOT.jar app.jar

ENV PORT=8086
EXPOSE 8086

ENTRYPOINT ["java", "-jar", "app.jar"]
