# CF8 EduApp Project (Coding Factory)

An Educational Management App System developed with Spring Boot backend as part of the Coding Factory bootcamp curriculum.

## Project Overview

EduApp is a comprehensive educational platform built with a modern SPA (Single Page Application) architecture, featuring a Spring Boot REST API backend.
##

### **Backend**
- Java 17(Amazon Corretto 17.0.15_6)
- Spring Boot 3.5.3
- Spring Data JPA
- Spring Security with JWT
- Spring Web (REST Controllers)
- Gradle 8.14.3
##

### **Database**
- MySQL
- Hibernate ORM
- JPA repositories
##

### **Authentication**
- JWT (JSON Web Tokens)
- Role-based authorization
- Secure password hashing
##

### Running the application
BUILD -> gradle clean build

RUN -> java -jar ./build/libs/schoolapp.jar
##

 ### Configuration
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/eduapp
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
