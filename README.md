# Cash Card REST API

A RESTful Cash Card API built as part of the official **Spring Academy - Building a REST API with Spring Boot** training.

The application models a simple family allowance system where users can manage digital cash cards. The project was developed throughout the course to learn and practice core Spring Boot backend development concepts, including REST APIs, persistence, security, testing, and TDD.

## 🎯 What I Practiced

- Building RESTful APIs with Spring Boot
- Creating and managing Cash Card resources
- CRUD operations
- Request validation
- Database persistence
- Spring Data JDBC
- Spring Security
- Authentication and authorization
- Test-driven development (TDD)
- REST API integration testing
- Application metrics

## 🛠️ Tech Stack

- Java
- Spring Boot
- Spring Web
- Spring Data JDBC
- Spring Security
- H2 Database
- JUnit 5
- REST APIs
- Gradle

## 📡 API

The application exposes REST endpoints for managing Cash Cards.

Typical operations include:

GET    /cashcards
GET    /cashcards/{id}
POST   /cashcards
PUT    /cashcards/{id}
DELETE /cashcards/{id}

Access to Cash Cards is secured through Spring Security, with authorization based on the authenticated user.

## 🧪 Testing

The project follows a test-driven approach and includes tests covering:

* REST endpoints
* Cash Card creation and retrieval
* Authorization
* Validation
* Persistence behavior
* HTTP response handling

Run the tests with:

./gradlew test

## 📚 Training

This project was created while completing:

**Spring Academy - Building a REST API with Spring Boot**

The training focuses on building a complete Spring Boot REST API while introducing Spring Boot, Spring Security, persistence, testing, TDD, metrics, and modern Spring development practices.

🔗 [https://spring.academy/courses/building-a-rest-api-with-spring-boot](https://spring.academy/courses/building-a-rest-api-with-spring-boot)

## 📌 Purpose

This repository serves as a learning project demonstrating my progression with the Spring ecosystem and foundational Java backend development practices.

The project was created as part of structured Spring training and is separate from my independently developed **Enterprise Order Suite**, which applies these concepts to a larger B2B backend system.
