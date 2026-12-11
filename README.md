# Events Project: CI/CD Pipeline with Jenkins, SonarQube, Nexus & Docker
 
A Spring Boot REST API for managing events, participants and logistics, shipped through a complete **DevOps CI/CD pipeline**: build, tests, code-quality analysis, artifact storage, containerization and automated deployment.
 
![Java](https://img.shields.io/badge/Java_17-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.4-6DB33F?style=flat&logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apachemaven&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat&logo=jenkins&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=flat&logo=sonarqube&logoColor=white)
![Nexus](https://img.shields.io/badge/Nexus-1B1C30?style=flat&logo=sonatype&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL_8-4479A1?style=flat&logo=mysql&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
 
---
 
## 🔄 CI/CD pipeline
 
```
GitHub ──► Jenkins
             │
             ├─ 1. Checkout            git clone (main)
             ├─ 2. Build               mvn compile
             ├─ 3. Unit tests          mvn test (JUnit, Mockito, JaCoCo)
             ├─ 4. Code quality        SonarQube analysis
             ├─ 5. Package             mvn install
             ├─ 6. Publish artifact    JAR ──► Nexus (maven-snapshots)
             ├─ 7. Build image         Multi-stage Dockerfile
             ├─ 8. Push image          ──► Nexus Docker registry + Docker Hub
             └─ 9. Deploy              docker compose up (app + MySQL)
```
 
Each Docker image is tagged both `latest` and with the Jenkins **build number**, so you can roll back to any build.
 
---
 
## 🧱 Application
 
Spring Boot 3 REST API (layered architecture: controllers → services → repositories → JPA entities).
 
**Domain model**
- **Event**: description, start/end dates, cost
- **Participant**: first/last name, role (`INVITE`, `ORGANISATEUR`, `SERVEUR`, `ANIMATEUR`)
- **Logistics**: description, reserved flag, unit price, quantity
 
**Endpoints** (base path `/events/event`)
 
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/addPart` | Add a participant |
| `POST` | `/addEvent/{id}` | Create an event and assign it to a participant |
| `POST` | `/addEvent` | Create an event with its participants |
| `PUT` | `/addAffectLog/{description}` | Add logistics to an event |
| `GET` | `/getLogs/{d1}/{d2}` | Reserved logistics for events between two dates |
 
**Other features**
- Scheduled job (every 60 s) that recalculates event costs from reserved logistics
- AOP aspect that logs the execution time of every service method
- Swagger UI via springdoc-openapi
- Monitoring via Spring Boot Actuator + Micrometer, exposing a **Prometheus** endpoint for **Grafana** dashboards
 
---
 
## 🚀 Run locally
 
**With Docker Compose (app + MySQL)**
```bash
docker compose up -d
```
- API: http://localhost:9020/events
- Swagger: http://localhost:9020/events/swagger-ui/index.html
- Metrics: http://localhost:9020/events/actuator/prometheus
 
**With Maven (in-memory H2 database)**
```bash
./mvnw spring-boot:run
```
- API: http://localhost:8089/events
- H2 console: http://localhost:8089/events/h2-console
 
---
 
## 📁 Project structure
 
```
├── Jenkinsfile              # CI/CD pipeline definition
├── Dockerfile               # Multi-stage build (Maven → JRE 17 Alpine)
├── docker-compose.yml       # App + MySQL deployment
├── pom.xml
└── src/main/java/tn/fst/eventsproject
    ├── controllers/         # REST endpoints
    ├── services/            # Business logic + scheduled cost job
    ├── repositories/        # Spring Data JPA
    ├── entities/            # Event, Participant, Logistics, Tache
    └── config/              # Performance-logging aspect
```
 
---
 
## 👩‍💻 Author
 
**Maissene Jradi**, Data Science Engineering student @ FST
[GitHub](https://github.com/MaisseneJradi) · [LinkedIn](https://www.linkedin.com/in/maissene-jradi-863b83368) · [Portfolio](https://maissene-jradi.vercel.app)
 
