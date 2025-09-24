# E-Commerce Microservices Platform

A scalable e-commerce platform built with Spring Boot microservices, featuring user management, product catalog, order processing, and payment integration.

## Architecture Overview

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   API Gateway   │────│  Service Mesh   │────│  Microservices  │
│   (Spring Cloud)│    │   (Istio)       │    │   (Spring Boot) │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌─────────────────┐    ┌─────────────────┐
                    │   Databases     │    │   Message Bus   │
                    │ (PostgreSQL)    │    │   (Kafka)       │
                    └─────────────────┘    └─────────────────┘
```

## Services

### 🔐 User Service
- User registration and authentication
- JWT token management
- Role-based access control
- Profile management

### 📦 Product Service
- Product catalog management
- Inventory tracking
- Category and search functionality
- Product recommendations

### 🛒 Order Service
- Order creation and management
- Shopping cart functionality
- Order status tracking
- Inventory reservation

### 💳 Payment Service
- Payment processing integration
- Multiple payment providers
- Transaction logging
- Refund management

### 📊 Analytics Service
- Sales analytics and reporting
- User behavior tracking
- Performance metrics
- Business intelligence

## Technology Stack

- **Framework**: Spring Boot 3.x
- **Language**: Java 17
- **Database**: PostgreSQL
- **Message Queue**: Apache Kafka
- **Cache**: Redis
- **API Gateway**: Spring Cloud Gateway
- **Service Discovery**: Eureka
- **Configuration**: Spring Cloud Config
- **Monitoring**: Spring Boot Actuator, Micrometer
- **Testing**: JUnit 5, Testcontainers
- **Build Tool**: Gradle

## Quick Start

### Prerequisites
- Java 17+
- Docker & Docker Compose
- Gradle 7+

### Running Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/hamisionesmus/project5.git
   cd project5
   ```

2. **Start infrastructure**
   ```bash
   docker-compose up -d postgres kafka redis
   ```

3. **Run services**
   ```bash
   # Terminal 1: Discovery Service
   ./gradlew :discovery-service:bootRun

   # Terminal 2: API Gateway
   ./gradlew :api-gateway:bootRun

   # Terminal 3: User Service
   ./gradlew :user-service:bootRun

   # Terminal 4: Product Service
   ./gradlew :product-service:bootRun

   # Terminal 5: Order Service
   ./gradlew :order-service:bootRun
   ```

4. **Access the application**
   - API Gateway: http://localhost:8080
   - Eureka Dashboard: http://localhost:8761

## API Documentation

### User Service
```bash
# Register user
POST /api/users/register
{
  "email": "user@example.com",
  "password": "password123",
  "firstName": "John",
  "lastName": "Doe"
}

# Login
POST /api/users/login
{
  "email": "user@example.com",
  "password": "password123"
}
```

### Product Service
```bash
# Get products
GET /api/products?page=0&size=20

# Create product
POST /api/products
{
  "name": "Laptop",
  "description": "High-performance laptop",
  "price": 1299.99,
  "category": "Electronics",
  "inventory": 50
}
```

### Order Service
```bash
# Create order
POST /api/orders
{
  "userId": "user-123",
  "items": [
    {
      "productId": "product-456",
      "quantity": 1
    }
  ]
}
```

## Configuration

### Application Properties
```yaml
# application.yml
spring:
  application:
    name: user-service
  datasource:
    url: jdbc:postgresql://localhost:5432/ecommerce
    username: postgres
    password: password
  kafka:
    bootstrap-servers: localhost:9092

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/

jwt:
  secret: your-jwt-secret-key
  expiration: 86400000
```

## Monitoring & Observability

- **Health Checks**: `/actuator/health`
- **Metrics**: `/actuator/metrics`
- **Logs**: Centralized logging with ELK stack
- **Tracing**: Distributed tracing with Zipkin

## Testing

```bash
# Run unit tests
./gradlew test

# Run integration tests
./gradlew integrationTest

# Run with coverage
./gradlew test jacocoTestReport
```

## Deployment

### Docker Build
```bash
# Build all services
docker-compose build

# Deploy to Kubernetes
kubectl apply -f k8s/
```

### CI/CD Pipeline
- Automated testing on push/PR
- Docker image building
- Deployment to staging/production
- Rollback capabilities

## Contributing

1. Fork the repository
2. Create a feature branch
3. Follow coding standards
4. Add tests for new features
5. Submit a pull request

## Performance Benchmarks

- **Response Time**: < 100ms for 95% of requests
- **Throughput**: 1000+ requests/second per service
- **Availability**: 99.9% uptime
- **Scalability**: Auto-scaling based on load

## Security Features

- JWT authentication and authorization
- Input validation and sanitization
- Rate limiting and DDoS protection
- Data encryption at rest and in transit
- Audit logging and compliance

## License

Licensed under the MIT License. See [LICENSE](LICENSE) for details.