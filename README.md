# 🚀 TP 19 - Orchestration de Microservices avec Spring Cloud

> **Spring Cloud Eureka, Gateway et OpenFeign**

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.8-brightgreen)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2025.0.0-blue)
![Java](https://img.shields.io/badge/Java-17-orange)

## 📋 Description

Ce projet démontre l'orchestration de microservices avec l'écosystème Spring Cloud. Il comprend :
- **Service Discovery** avec Eureka Server
- **API Gateway** avec Spring Cloud Gateway
- **Communication inter-services** avec OpenFeign

## 🏗️ Architecture

```
                    ┌─────────────────┐
                    │  Eureka Server  │
                    │   (Port 8761)   │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
     ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
     │   Gateway   │  │   Client    │  │  Autres MS  │
     │ (Port 8888) │  │ (Port 8088) │  │    (...)    │
     └─────────────┘  └─────────────┘  └─────────────┘
```

## 📂 Structure du Projet

```
├── Eureka-Server/          # Service de découverte
│   └── Port: 8761
├── GateWay/                 # API Gateway
│   └── Port: 8888
└── Client/                  # Service Client (SERVICE-CLIENT)
    └── Port: 8088
```

## 🛠️ Technologies Utilisées

| Technologie | Version | Description |
|-------------|---------|-------------|
| Spring Boot | 3.5.8 | Framework principal |
| Spring Cloud | 2025.0.0 | Suite microservices |
| Eureka Server | - | Service Discovery |
| Spring Cloud Gateway | - | API Gateway |
| OpenFeign | - | Client HTTP déclaratif |
| Lombok | - | Réduction du boilerplate |
| JPA/Hibernate | - | Persistance des données |
| Java | 17 | Langage de programmation |

## 🚀 Démarrage

### Prérequis
- Java 17+
- Maven 3.6+

### Ordre de lancement

> ⚠️ **Important** : Les services doivent être lancés dans cet ordre !

#### 1. Eureka Server (Service Discovery)
```bash
cd Eureka-Server
./mvnw spring-boot:run
```
📍 Accès : http://localhost:8761

#### 2. Gateway (API Gateway)
```bash
cd GateWay
./mvnw spring-boot:run
```
📍 Accès : http://localhost:8888

#### 3. Client Service
```bash
cd Client
./mvnw spring-boot:run
```
📍 Accès : http://localhost:8088

## 🔗 Endpoints API

### Service Client (Direct)

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| `GET` | `/clients` | Liste tous les clients |
| `GET` | `/client/{id}` | Récupère un client par ID |

### Via Gateway

| Méthode | Endpoint | Route vers |
|---------|----------|------------|
| `GET` | `http://localhost:8888/clients` | SERVICE-CLIENT |
| `GET` | `http://localhost:8888/client/{id}` | SERVICE-CLIENT |

## 📊 Modèle de Données

### Entité Client

```java
@Entity
public class Client {
    @Id
    @GeneratedValue
    private Long id;
    private String nom;
    private Float age;
}
```

## 🖼️ Captures d'écran

### Eureka Dashboard
![Eureka Dashboard](docs/eureka-dashboard.png)

*Le dashboard Eureka affiche les instances enregistrées : GATEWAY et SERVICE-CLIENT*

## 📝 Configuration

### Eureka Server (`application.properties`)
```properties
spring.application.name=Eureka-Server
server.port=8761
eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false
```

### Gateway (`application.properties`)
```properties
server.port=8888
spring.application.name=Gateway
spring.cloud.discovery.enabled=true
eureka.instance.hostname=localhost
```

### Routes Gateway (`app.yml`)
```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: r1
          uri: "http://localhost:8088"
          predicates:
            - Path=/clients/**
        - id: r2
          uri: "http://localhost:8088"
          predicates:
            - Path=/client/*
```

### Client Service (`application.properties`)
```properties
server.port=8088
spring.application.name=SERVICE-CLIENT
eureka.client.service-url.defaultZone=http://localhost:8761/eureka/
eureka.instance.hostname=localhost
eureka.instance.prefer-ip-address=true
```

## 🧪 Tests

```bash
# Tester les endpoints via Gateway
curl http://localhost:8888/clients
curl http://localhost:8888/client/1

# Tester les endpoints directement
curl http://localhost:8088/clients
curl http://localhost:8088/client/1
```

## 👨‍💻 Auteur

- **Abderrahmane** - *5IIR - Architecture Composants d'Entreprise*

## 📄 Licence

Ce projet est réalisé dans le cadre d'un TP académique.

---

<p align="center">
  <b>🎓 TP 19 - 5IIR | Architecture Composants d'Entreprise</b>
</p>
