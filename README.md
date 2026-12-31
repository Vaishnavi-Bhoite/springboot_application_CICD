# Spring Boot Application CI/CD Pipeline Using Jenkins, Gradle and Docker

## Project Overview

This project demonstrates an automated CI/CD pipeline for a Spring Boot application using Jenkins, Gradle, Docker, and AWS EC2.

The pipeline automatically checks out source code from GitHub, builds the application using Gradle, transfers the executable JAR and Dockerfile to an Ubuntu EC2 instance, creates a Docker image, pushes it to Docker Hub, and deploys the application on the EC2 server.

## Technologies Used

- **Source Code Management:** Git, GitHub
- **CI/CD:** Jenkins
- **Build Tool:** Gradle
- **Programming Language:** Java 21
- **Application:** Spring Boot (Spring PetClinic)
- **Containerization:** Docker
- **Container Registry:** Docker Hub
- **Cloud Platform:** AWS EC2
- **Server OS:** Ubuntu Linux
- **Remote Execution:** SSH, Publish Over SSH Jenkins Plugin

## CI/CD Pipeline Workflow

1. **Git Checkout:** Jenkins pulls the application source code and Dockerfile from GitHub.
2. **Gradle Build:** Gradle compiles the application, runs tests, and generates an executable JAR file.
3. **File Transfer:** Jenkins transfers the generated JAR and Dockerfile to the Ubuntu EC2 Docker server using SSH.
4. **Docker Build:** Jenkins executes Docker commands remotely to create the application image.
5. **Docker Push:** The generated image is pushed to Docker Hub.
6. **Deployment:** Jenkins deploys the Docker container on the EC2 instance.

## Pipeline Architecture

GitHub → Jenkins → Gradle Build → SSH File Transfer → AWS EC2 → Docker Build → Docker Hub → Deployment

## Docker Configuration

The application is packaged using a Dockerfile based on the Eclipse Temurin Java 21 JRE image.

The Docker image contains the executable Spring Boot JAR and runs the application using Java.

## AWS EC2 Configuration

- Ubuntu EC2 instance configured as the Docker server.
- Docker installed and configured.
- Jenkins connected to EC2 using SSH.
- Application deployed as a Docker container.

## Key Learning Outcomes

- Implemented a CI/CD pipeline using Jenkins Declarative Pipeline.
- Integrated GitHub with Jenkins for source code management.
- Automated Java application builds using Gradle.
- Worked with executable Spring Boot JAR files.
- Automated Docker image creation and Docker Hub publishing.
- Configured remote server communication using SSH.
- Deployed a containerized application on AWS EC2.

## Repository

GitHub: https://github.com/Vaishnavi-Bhoite/springboot_application_CICD

Docker Hub Image: `vaishnavibhoite/springboot_application_cicd:latest`

---

**Note:** This project is created for hands-on learning and practical implementation of CI/CD and DevOps workflows.
