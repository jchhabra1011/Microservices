
# Microservices Project

## Overview
This project demonstrates splitting a monolithic Task Manager application into two independent microservices following the 12‑Factor App principles.

Services included:

- **Task Service (Port 8081)** – Manages task CRUD operations
- **User Service (Port 8082)** – Manages user CRUD operations

Each service:
- Runs independently
- Has its own database (Database‑per‑Service pattern)
- Is built using Spring Boot, Spring Data JPA, and REST APIs
- Can be deployed and scaled independently

---

## Project Structure
```
microservices
│
├── task-service
│   ├── pom.xml
│   └── src
│       └── main
│           ├── java
│           │   └── <task service source files>
│           └── resources
│               └── application.properties
│
├── user-service
│   ├── pom.xml
│   └── src
│       └── main
│           ├── java
│           │   └── <user service source files>
│           └── resources
│               └── application.properties
│
└── pom.xml (parent)
```

---

## Running the Services

### Start User Service
```
cd user-service
mvn spring-boot:run
```

### Start Task Service
```
cd task-service
mvn spring-boot:run
```

---

## Key Concepts Demonstrated
- Microservice decomposition
- Independent deployment of services
- Database-per-service architecture
- RESTful API design
- Parent–child Maven multi-module setup

---

## Next Enhancements
- Service-to-service communication using Feign Client
- API Gateway integration
- Docker containerization
- Service discovery using Eureka