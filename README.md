# Folio API Gateway

The API Gateway serves as the entry point for all microservices in the Folio project. Folio is an innovative platform that transforms resumes into live, interactive portfolio websites, making it easier for professionals to showcase their skills and experiences online.

## Overview

This API Gateway is built using Spring Cloud Gateway and acts as a reverse proxy, routing requests to various microservices within the Folio ecosystem. It provides centralized routing, load balancing, security, and monitoring capabilities.

## Features

- **Centralized Routing**: Routes requests to appropriate microservices based on path predicates
- **CORS Support**: Configured to allow cross-origin requests from any origin
- **Actuator Endpoints**: Provides health checks and monitoring capabilities
- **Reactive Architecture**: Built on Spring WebFlux for high performance and scalability

## Architecture

The API Gateway routes requests to the following microservices:

- **Resume Parser Service** (Port 8081): Handles resume parsing and data extraction
- **Portfolio Service** (Port 8082): Manages portfolio generation and website creation

## Prerequisites

- Java 17 or higher
- Gradle 7.0+ (or use the included Gradle wrapper)

## Installation

1. Clone the repository:
   ```bash
   git clone git@github.com:I-Make-Tech/api-gateway.git
   cd folio/api-gateway
   ```

2. Build the project:
   ```bash
   ./gradlew build
   ```

## Configuration

The application is configured via `src/main/resources/application.yml`. Key configurations include:

- **Server Port**: 8080
- **Routes**:
  - `/resume/**` → Resume Parser Service (localhost:8081)
  - `/portfolio/**` → Portfolio Service (localhost:8082)
- **CORS**: Allows all origins and common HTTP methods

## Running the Application

1. Ensure the dependent microservices (Resume Parser and Portfolio Service) are running on their respective ports.

2. Start the API Gateway:
   ```bash
   ./gradlew bootRun
   ```

The API Gateway will start on port 8080.

## API Endpoints

### Resume Parser Routes
All requests to `/resume/**` are forwarded to the Resume Parser Service.

### Portfolio Service Routes
All requests to `/portfolio/**` are forwarded to the Portfolio Service.

### Health Check
- `GET /actuator/health` - Application health status

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request