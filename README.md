# DevOps Spring Boot and Angular Project

Full-stack academic project built with a Spring Boot backend and an Angular frontend. The project manages business entities such as products, stocks, suppliers, operators, invoices, and invoice details, with REST APIs, persistence, Docker support, Jenkins pipeline configuration, and frontend views.

## Tech Stack

- Backend: Java, Spring Boot, Spring Data JPA, Maven
- Frontend: Angular, TypeScript, Bootstrap, Angular Material
- Database: MySQL
- DevOps: Docker, Docker Compose, Jenkins Pipeline, Prometheus endpoint
- Testing: JUnit, Mockito

## Project Structure

```text
.
├── DevOps_Project/          # Spring Boot backend
│   ├── src/main/java/       # Controllers, entities, repositories, services
│   ├── src/test/java/       # Unit and mock tests
│   ├── Dockerfile
│   ├── docker-compose.yaml
│   ├── jenkinsfile
│   └── pom.xml
│
├── DevOps_Project_Front/    # Angular frontend
│   ├── src/app/             # Angular components and services
│   ├── Dockerfile
│   ├── angular.json
│   ├── package.json
│   └── package-lock.json
│
└── README.md
```

## Main Features

- Product management
- Stock management
- Supplier management
- Operator management
- Invoice and invoice detail management
- REST API endpoints for backend operations
- Angular frontend for user interaction
- MySQL database integration
- Dockerized backend and frontend setup
- Jenkins pipeline for CI/CD workflow
- Prometheus monitoring endpoint

## Backend Setup

Go to the backend folder:

```bash
cd DevOps_Project
```

Run the Spring Boot application:

```bash
./mvnw spring-boot:run
```

On Windows Git Bash:

```bash
./mvnw.cmd spring-boot:run
```

The backend runs by default on:

```text
http://localhost:8089/devops_project
```

## Frontend Setup

Go to the frontend folder:

```bash
cd DevOps_Project_Front
```

Install dependencies:

```bash
npm install
```

Start the Angular application:

```bash
npm start
```

The frontend usually runs on:

```text
http://localhost:4200
```

## Docker Setup

From the backend folder, run:

```bash
cd DevOps_Project
docker compose up -d
```

This starts the MySQL database, backend service, and Angular frontend according to the Docker Compose configuration.

## Notes

- Database credentials in the default local configuration are intended for development only.
- Before deploying publicly, replace default credentials with environment variables or secure secrets.
- The generated Angular documentation folder is intentionally excluded from the GitHub-ready version to keep the repository clean.

## Suggested GitHub Description

Spring Boot and Angular full-stack DevOps project with MySQL, Docker, Jenkins CI/CD configuration, REST APIs, and business management modules for products, stocks, suppliers, operators, and invoices.
