# TP 32 : Mise en place d'un pipeline CI/CD microservices avec Jenkins, GitHub, SonarQube, Docker Compose et Ngrok

## 📸 Screenshots

<img width="1920" height="1080" alt="1" src="https://github.com/user-attachments/assets/e067729f-cb5e-42c9-bd03-bc00001c8e1b" />
<img width="1920" height="1080" alt="2" src="https://github.com/user-attachments/assets/0152addc-a563-4849-ac72-6a8783ad6c8b" />

## 📋 Table des matières

- [Vue d'ensemble](#-vue-densemble)
- [Architecture](#-architecture)
- [Technologies utilisées](#-technologies-utilisées)
- [Microservices](#-microservices)
- [Infrastructure](#-infrastructure)
- [Prérequis](#-prérequis)
- [Installation et déploiement](#-installation-et-déploiement)
- [Configuration](#-configuration)
- [Accès aux services](#-accès-aux-services)
- [Pipeline CI/CD](#-pipeline-cicd)

## 🎯 Vue d'ensemble

Ce projet démontre la mise en place d'une architecture microservices complète avec un pipeline CI/CD automatisé. Il combine plusieurs technologies modernes pour créer une solution scalable et maintenable qui gère des entités Client et Voiture via des services REST.

### Objectifs principaux

- ✅ Mise en place d'une architecture microservices avec Spring Cloud
- ✅ Service discovery avec Eureka et Consul
- ✅ API Gateway centralisée pour le routage
- ✅ Analyse de qualité du code avec SonarQube
- ✅ Conteneurisation avec Docker et orchestration avec Docker Compose
- ✅ Intégration continue avec Jenkins
- ✅ Exposition sécurisée via Ngrok

## 🏗️ Architecture

Le projet suit une architecture microservices moderne avec les composants suivants:

```
┌─────────────┐
│   GitHub    │ ◄─── Code Source
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Jenkins   │ ◄─── CI/CD Pipeline
└──────┬──────┘
       │
       ├──► SonarQube (Analyse de qualité)
       │
       ▼
┌─────────────────────────────────────┐
│         Docker Compose              │
├─────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐│
│  │ Eureka Server│  │    Consul    ││
│  └──────────────┘  └──────────────┘│
│           │                         │
│  ┌────────▼─────────┐              │
│  │   API Gateway    │              │
│  └────────┬─────────┘              │
│           │                         │
│  ┌────────┴─────────┐              │
│  │                  │              │
│  ▼                  ▼              │
│ ┌──────────┐  ┌──────────┐        │
│ │ Client   │  │   Car    │        │
│ │ Service  │  │ Service  │        │
│ └────┬─────┘  └────┬─────┘        │
│      │             │               │
│      └──────┬──────┘               │
│             ▼                       │
│      ┌──────────┐                  │
│      │  MySQL   │                  │
│      └──────────┘                  │
│             │                       │
│      ┌──────▼─────┐                │
│      │ phpMyAdmin │                │
│      └────────────┘                │
└─────────────────────────────────────┘
       │
       ▼
┌─────────────┐
│    Ngrok    │ ◄─── Exposition externe
└─────────────┘
```

## 🛠️ Technologies utilisées

### Backend & Microservices
- **Java 17** - Langage de programmation
- **Spring Boot 3.2.0** - Framework de développement
- **Spring Cloud 2023.0.0** - Outils microservices
  - Spring Cloud Netflix Eureka - Service discovery
  - Spring Cloud Gateway - API Gateway
  - Spring Cloud Consul - Configuration et discovery
- **Spring Data JPA** - Persistence des données
- **Spring Data REST** - Exposition REST automatique

### Base de données
- **MySQL 8.0** - Base de données relationnelle
- **Hibernate** - ORM (Object-Relational Mapping)
- **phpMyAdmin** - Interface d'administration MySQL

### DevOps & CI/CD
- **Docker** - Conteneurisation
- **Docker Compose** - Orchestration des conteneurs
- **Jenkins** - Serveur d'intégration continue
- **SonarQube** - Analyse de qualité du code
- **PostgreSQL 15** - Base de données pour SonarQube
- **Ngrok** - Exposition des services locaux

### Build & Outils
- **Maven 3.8.5** - Gestion des dépendances et build
- **Lombok** - Réduction du code boilerplate
- **Eclipse Temurin 17** - Runtime JDK

## 🎯 Microservices

### 1. Eureka Server (Port 8761)

**Rôle**: Service registry pour la découverte de services

**Dépendances principales:**
- `spring-cloud-starter-netflix-eureka-server`

**Configuration:**
- N'enregistre pas lui-même dans le registre
- Point central pour l'enregistrement de tous les microservices

**Fichiers clés:**
- `server_eureka/pom.xml`
- `server_eureka/src/main/resources/application.yml`
- `server_eureka/Dockerfile`

### 2. Gateway Service (Port 8888)

**Rôle**: Point d'entrée unique pour tous les microservices, routage intelligent

**Dépendances principales:**
- `spring-cloud-starter-gateway`
- `spring-cloud-starter-netflix-eureka-client`

**Fonctionnalités:**
- Routage dynamique basé sur Eureka
- Load balancing
- Intégration avec Consul pour la configuration

**Fichiers clés:**
- `gateway/pom.xml`
- `gateway/src/main/resources/application.yml`
- `gateway/Dockerfile`

### 3. Client Service (Port 8088)

**Rôle**: Gestion des entités Client

**Dépendances principales:**
- `spring-boot-starter-data-jpa`
- `spring-boot-starter-data-rest`
- `spring-boot-starter-web`
- `spring-cloud-starter-netflix-eureka-client`
- `mysql-connector-java`

**Base de données:**
- Database: `clientservicedb`
- Auto-création si inexistante

**Fichiers clés:**
- `client/pom.xml`
- `client/src/main/resources/application.yml`
- `client/Dockerfile`

### 4. Car Service (Port 8089, exposé sur 8095)

**Rôle**: Gestion des entités Voiture

**Dépendances principales:**
- `spring-boot-starter-data-jpa`
- `spring-boot-starter-data-rest`
- `spring-boot-starter-web`
- `spring-cloud-starter-netflix-eureka-client`
- `mysql-connector-j`

**Base de données:**
- Database: `carservicedb`
- Auto-création si inexistante

**Fichiers clés:**
- `car/pom.xml`
- `car/src/main/resources/application.yml`
- `car/Dockerfile`

## 🔧 Infrastructure

### Service Discovery

Le projet utilise deux mécanismes de service discovery:

1. **Netflix Eureka**
   - Registry centralisé sur le port 8761
   - Tous les services s'enregistrent automatiquement

2. **Consul**
   - Configuration distribuée
   - Health checking
   - Port 8500

### Docker Compose

Deux fichiers Docker Compose:

1. **`deploy/docker-compose.yml`** - Stack microservices complète
   - MySQL avec health check
   - Consul
   - Eureka Server
   - Gateway Service
   - Client Service
   - Car Service (Voiture)
   - phpMyAdmin

2. **`sonarqube-compose.yml`** - Stack SonarQube
   - SonarQube (port 9999)
   - PostgreSQL 15 (base de données SonarQube)

### Dockerfiles Multi-stage

Tous les microservices utilisent des Dockerfiles multi-stage pour optimiser la taille des images:

**Stage 1 - Builder:**
- Image: `maven:3.8.5-openjdk-17`
- Compilation du projet avec Maven
- Création du JAR

**Stage 2 - Runtime:**
- Image: `eclipse-temurin:17-jdk-alpine`
- Copie uniquement du JAR compilé
- Réduction significative de la taille de l'image finale

## 📦 Prérequis

- **Docker** (version 20.10 ou supérieure)
- **Docker Compose** (version 3.8 ou supérieure)
- **Maven 3.8+** (optionnel, pour build local)
- **Java 17** (optionnel, pour exécution locale)
- **Jenkins** (pour CI/CD)
- **Ngrok** (pour exposition externe)

## 🚀 Installation et déploiement

### 1. Démarrage de SonarQube

```bash
# Démarrer SonarQube et sa base de données PostgreSQL
docker-compose -f sonarqube-compose.yml up -d

# Vérifier que SonarQube est démarré
docker-compose -f sonarqube-compose.yml ps

# Accéder à SonarQube
# URL: http://localhost:9999
# Credentials par défaut: admin / admin
```

### 2. Configuration des variables d'environnement

Créez un fichier `.env` dans le dossier `deploy/` avec le contenu suivant:

```env
# MySQL Configuration
MYSQL_ROOT_PASSWORD=rootpassword
MYSQL_DATABASE_CLIENT=clientservicedb
MYSQL_PORT=3306

# Database Credentials
SPRING_DATASOURCE_USERNAME=root
SPRING_DATASOURCE_PASSWORD=rootpassword

# Database URLs
SPRING_DATASOURCE_URL_CLIENT=jdbc:mysql://mysql:3306/clientservicedb?createDatabaseIfNotExist=true
SPRING_DATASOURCE_URL_CAR=jdbc:mysql://mysql:3306/carservicedb?createDatabaseIfNotExist=true

# Service Ports
EUREKA_PORT=8761
GATEWAY_PORT=8888
CLIENT_PORT=8088
CAR_PORT=8095
CONSUL_PORT=8500
PHPMYADMIN_PORT=8081

# Consul Configuration
CONSUL_HOST=consul
```

### 3. Démarrage de la stack microservices

```bash
# Se placer dans le dossier deploy
cd deploy

# Construire et démarrer tous les services
docker-compose up -d --build

# Suivre les logs
docker-compose logs -f

# Vérifier que tous les services sont démarrés
docker-compose ps
```

### 4. Ordre de démarrage

Docker Compose gère automatiquement l'ordre de démarrage avec les dépendances:

1. **MySQL** (avec health check)
2. **Consul**
3. **Eureka Server**
4. **Gateway Service**
5. **Client Service**
6. **Car Service**
7. **phpMyAdmin**

### 5. Vérification du déploiement

```bash
# Vérifier les logs Eureka
docker-compose logs eureka-server

# Vérifier les logs Gateway
docker-compose logs gateway-service

# Vérifier MySQL
docker-compose exec mysql mysql -uroot -prootpassword -e "SHOW DATABASES;"
```

## ⚙️ Configuration

### Ports des services

| Service | Port | Description |
|---------|------|-------------|
| Eureka Server | 8761 | Service registry dashboard |
| Gateway | 8888 | API Gateway |
| Client Service | 8088 | Service de gestion des clients |
| Car Service | 8095 | Service de gestion des voitures |
| Consul | 8500 | Service discovery & configuration |
| MySQL | 3306 | Base de données |
| phpMyAdmin | 8081 | Interface MySQL |
| SonarQube | 9999 | Analyse de code |

### Configuration Spring Cloud

Tous les microservices sont configurés pour:
- S'enregistrer auprès d'Eureka
- Utiliser Consul pour la configuration
- Se connecter à MySQL avec auto-création des bases

### Profils Spring

- **docker**: Profil utilisé dans les conteneurs
- Configuration adaptée pour l'environnement Docker (hostnames, ports)

## 🌐 Accès aux services

### Eureka Dashboard
```
http://localhost:8761
```
Visualiser tous les services enregistrés

### API Gateway
```
http://localhost:8888
```
Point d'entrée unique pour accéder aux microservices

### Consul UI
```
http://localhost:8500
```
Interface de gestion Consul

### phpMyAdmin
```
http://localhost:8081
Server: mysql
Username: root
Password: rootpassword
```

### SonarQube
```
http://localhost:9999
Username: admin
Password: admin (à changer au premier login)
```

### Exemples d'API

**Via le Gateway:**

```bash
# Lister les clients
curl http://localhost:8888/SERVICE-CLIENT/clients

# Lister les voitures
curl http://localhost:8888/SERVICE-CAR/cars
```

**Directement (sans passer par le Gateway):**

```bash
# Client Service
curl http://localhost:8088/clients

# Car Service  
curl http://localhost:8095/cars
```

## 🔄 Pipeline CI/CD

### Workflow Jenkins

1. **Source Control Management (SCM)**
   - Connection à GitHub
   - Récupération du code source

2. **Build**
   - Compilation Maven de chaque microservice
   - Exécution des tests unitaires
   - Création des artefacts JAR

3. **Code Quality Analysis**
   - Analyse SonarQube
   - Vérification des règles de qualité
   - Génération des rapports

4. **Docker Build**
   - Construction des images Docker multi-stage
   - Tag des images avec le numéro de build

5. **Deploy**
   - Déploiement via Docker Compose
   - Mise à jour des services

6. **Ngrok Exposure**
   - Exposition des services via Ngrok
   - Génération d'URLs publiques temporaires

### Configuration Jenkins

**Jenkinsfile type pour un microservice:**

```groovy
pipeline {
    agent any
    
    tools {
        maven 'Maven-3.8.5'
        jdk 'JDK-17'
    }
    
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/your-repo.git'
            }
        }
        
        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }
        
        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }
        
        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'mvn sonar:sonar'
                }
            }
        }
        
        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
        
        stage('Docker Build & Push') {
            steps {
                sh 'docker-compose build'
            }
        }
        
        stage('Deploy') {
            steps {
                sh 'docker-compose up -d'
            }
        }
    }
    
    post {
        always {
            cleanWs()
        }
    }
}
```

### SonarQube Integration

**Configuration Maven pour SonarQube:**

Ajouter dans le `pom.xml` de chaque service:

```xml
<properties>
    <sonar.host.url>http://localhost:9999</sonar.host.url>
    <sonar.login>your-sonar-token</sonar.login>
</properties>
```

**Analyse du code:**

```bash
# Pour chaque microservice
cd service-name
mvn clean verify sonar:sonar \
  -Dsonar.projectKey=service-name \
  -Dsonar.host.url=http://localhost:9999 \
  -Dsonar.login=your-token
```

### Ngrok Configuration

**Exposition du Gateway:**

```bash
# Installer Ngrok
# Puis exposer le gateway
ngrok http 8888

# Ou exposer Eureka
ngrok http 8761
```

Ngrok générera une URL publique temporaire pour accéder aux services de n'importe où.

## 🛟 Dépannage

### Les services ne démarrent pas

```bash
# Vérifier les logs
docker-compose logs [service-name]

# Redémarrer un service spécifique
docker-compose restart [service-name]

# Redémarrer toute la stack
docker-compose down && docker-compose up -d
```

### MySQL connection refused

```bash
# Vérifier que MySQL est démarré
docker-compose ps mysql

# Vérifier les logs MySQL
docker-compose logs mysql

# Se connecter à MySQL
docker-compose exec mysql mysql -uroot -p
```

### Services non enregistrés dans Eureka

1. Vérifier que Eureka est démarré
2. Attendre 30-60 secondes (le heartbeat prend du temps)
3. Vérifier les logs du service concerné
4. Vérifier la configuration `application.yml`

### SonarQube ne démarre pas

```bash
# Vérifier les logs
docker-compose -f sonarqube-compose.yml logs

# Vérifier PostgreSQL
docker-compose -f sonarqube-compose.yml exec sonarqube-db psql -U sonar -d sonarqube

# Augmenter la mémoire (si nécessaire)
# Éditer sonarqube-compose.yml et ajouter:
# environment:
#   - SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true
```

## 📝 Commandes utiles

### Docker Compose

```bash
# Démarrer tous les services
docker-compose up -d

# Arrêter tous les services
docker-compose down

# Voir les logs en temps réel
docker-compose logs -f

# Reconstruire et redémarrer
docker-compose up -d --build

# Voir l'état des services
docker-compose ps

# Supprimer les volumes (attention: perte de données!)
docker-compose down -v
```

### Maven

```bash
# Build d'un service
cd service-name
mvn clean package

# Lancer les tests
mvn test

# Lancer en local (sans Docker)
mvn spring-boot:run
```

### Docker

```bash
# Voir les conteneurs en cours
docker ps

# Voir toutes les images
docker images

# Nettoyer les images inutilisées
docker image prune -a

# Voir les logs d'un conteneur
docker logs -f [container-name]

# Entrer dans un conteneur
docker exec -it [container-name] /bin/sh
```

## 📚 Structure du projet

```
.
├── car/                          # Microservice Car
│   ├── src/
│   ├── pom.xml
│   └── Dockerfile
├── client/                       # Microservice Client
│   ├── src/
│   ├── pom.xml
│   └── Dockerfile
├── gateway/                      # API Gateway
│   ├── src/
│   ├── pom.xml
│   └── Dockerfile
├── server_eureka/               # Eureka Server
│   ├── src/
│   ├── pom.xml
│   └── Dockerfile
├── deploy/
│   ├── docker-compose.yml       # Orchestration des microservices
│   └── .env                     # Variables d'environnement
├── sonarqube-compose.yml        # Stack SonarQube
└── README.md                     # Cette documentation
```

## 🎓 Concepts clés

### Service Discovery
Les microservices s'enregistrent automatiquement auprès d'Eureka, permettant une découverte dynamique sans configuration manuelle des endpoints.

### API Gateway Pattern
Tous les appels passent par le Gateway qui route vers le bon service, offrant un point d'entrée unique et simplifiant la gestion des CORS, authentification, etc.

### Configuration externalisée
Consul permet de centraliser la configuration et de la modifier sans redéployer les services.

### Containerisation
Docker assure la portabilité et l'isolation des services, Docker Compose orchestre l'ensemble.

### CI/CD
Jenkins automatise le cycle build-test-deploy, SonarQube garantit la qualité du code.

## 🤝 Contribution

Ce projet est un TP académique démontrant les bonnes pratiques de développement microservices et DevOps.

## 📄 Licence

Projet académique - TP 32

---

**Développé avec ❤️ dans le cadre du TP 32 - Architecture Microservices et CI/CD**
