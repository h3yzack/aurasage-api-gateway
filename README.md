# AuraSage API Gateway

A Spring Cloud Gateway service that provides routing and security for AuraSage microservices.

## Features

- **Service Routing**: Routes requests to document and storage services
- **Security**: OAuth2 JWT resource server integration  
- **Service Discovery**: Eureka client integration
- **API Documentation**: Swagger UI aggregation from downstream services

## Configuration

### Server
- **Port**: 9090
- **Application Name**: aurasage-api-gateway

### Routes
- `/documents/v1/**` → aurasage-document-service
- `/storage/v1/**` → aurasage-storage-service
- `/.well-known/jwks.json` → iam-service

### API Documentation
Access Swagger UI at: `http://localhost:9090/openapi/swagger-ui.html`

## Requirements

- Java 17+
- Gradle 8.x
- Eureka Discovery Server running on `localhost:8761`

## Getting Started

1. **Start Eureka Server** (required dependency)
2. **Run the gateway**:
   ```bash
   ./gradlew bootRun
   ```
3. **Access services** through gateway at `http://localhost:9090`

## Dependencies

- Spring Boot 3.5.5
- Spring Cloud Gateway
- Spring Security (OAuth2)
- Netflix Eureka Client
- SpringDoc OpenAPI

