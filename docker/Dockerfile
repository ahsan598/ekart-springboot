FROM openjdk:8u151-jdk-alpine3.7

WORKDIR /usr/src/app

COPY target/*.jar app.jar

EXPOSE 8070

ENTRYPOINT ["java","-jar","app.jar"]