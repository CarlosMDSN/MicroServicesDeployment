# MicroServicesDeployment
Deployment of Catalog and Order microservices using Docker Compose and GHCR

# Lab 8 – GHCR and Microservices Deployment

## Project Overview

This project deploys the Catalog and Order microservices
using Docker Compose and GitHub Container Registry (GHCR).

GitHub Actions automatically builds, tests and publishes
the Docker images with the lab8 tag.

## Deployment

The following command downloads both Docker images:

    docker compose -f compose-deploy.yaml pull

The following command starts both microservices:

    docker compose -f compose-deploy.yaml up -d

The Catalog service runs on port 8081 and the Order
service runs on port 8082.

## GHCR Packages

### Catalog Service

![Catalog GHCR Package](images/catalog-ghcr.png)

### Order Service

![Order GHCR Package](images/order-ghcr.png)

## Running Docker Containers

Both microservices were successfully downloaded from
GHCR and started using Docker Compose.

![Running Containers](images/docker-containers.png)

## Order-to-Catalog Communication

An order was successfully created using Product ID 1
with a quantity of 2.

The Order service returned HTTP 201 Created.

![Order Communication](images/order-catalog-communication.png)

## Database Persistence

The Catalog database uses a named Docker volume
called catalog_data.

Both containers were stopped and recreated using:

    docker compose -f compose-deploy.yaml down
    docker compose -f compose-deploy.yaml up -d

The products were successfully retrieved after
restarting the containers.

![Database Persistence](images/database-persistence.png)

## Reflection Questions

### 1. Why must Maven package run before building the Docker image?

Maven compiles and tests the Java application and creates
the JAR file. Docker then copies this JAR file into the
Docker image.

### 2. Why does the deployment repository not need the Java source code?

The applications are already compiled and packaged inside
the Docker images published to GHCR. Docker Compose only
needs to download and run these images.

### 3. Why does Order use catalog instead of localhost?

Localhost refers to the Order container itself.
Docker Compose provides a shared network where containers
can communicate using their service names. Therefore,
Order uses http://catalog:8081 to communicate with Catalog.