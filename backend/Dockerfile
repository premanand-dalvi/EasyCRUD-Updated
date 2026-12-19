
##MULTI-STAGE DOCKERFILE##
#stage-1 building stage
FROM maven:3.10.2-eclipse-temurin-17-alpine AS bobthebuilder
WORKDIR /app
COPY . .
RUN mvn clean package -DskipTests

#stage-2 application stage
FROM eclipse-temurin:17-jre-alpine
COPY --from=bobthebuilder /app/target/*.jar app.jar
EXPOSE 8080
CMD ["java","-jar","app.jar"]
