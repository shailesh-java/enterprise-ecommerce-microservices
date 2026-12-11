
# Enterprise E-Commerce Microservices Architecture

## 1. High-Level Architecture

```text
                    CUSTOMER / ADMIN
                           |
                           v
                     API GATEWAY
                           |
          +----------------+----------------+
          |                |                |
          v                v                v
      AUTH SERVICE    USER SERVICE    PRODUCT SERVICE
          |                |                |
          v                v                v
       Auth DB           User DB          Product DB

          +----------------+----------------+
                           |
          +----------------+----------------+
          |                |                |
          v                v                v
    INVENTORY SERVICE   CART SERVICE    ORDER SERVICE
          |                |                |
          v                v                v
     Inventory DB         Cart DB          Order DB
                           |
                           v
                    PAYMENT SERVICE
                           |
                           v
                       Payment DB
                           |
                           v
                  NOTIFICATION SERVICE
                           |
                           v
                    Notification DB


       EUREKA SERVER = Service Discovery

       APACHE KAFKA = Asynchronous Communication

       MONGODB = Separate Database for Each Service
```

## 2. Main Components

- Customer/Admin: Uses the e-commerce application.
- API Gateway: Entry point for incoming API requests.
- Eureka Server: Helps services discover each other.
- Auth Service: Registration, login and JWT authentication.
- User Service: Manages user profiles.
- Product Service: Manages products.
- Inventory Service: Manages product stock.
- Cart Service: Manages shopping carts.
- Order Service: Manages customer orders.
- Payment Service: Handles mock payments.
- Notification Service: Sends order-related notifications.
- MongoDB: Stores service-specific data.
- Apache Kafka: Supports asynchronous event communication.

## 3. Important Architecture Rule

Each microservice owns its own database.

One service must not directly access another service's database.

Services communicate through APIs or events.

## 4. Service Communication

### Synchronous Communication
- REST APIs are used for communication between services.
- OpenFeign is used to simplify HTTP communication between microservices.

### Asynchronous Communication
- Apache Kafka is used for event-based communication.
- Services can publish and consume events without waiting for an immediate response.

## 5. Service Discovery

- Netflix Eureka Server acts as the Service Discovery Server.
- Each microservice registers itself with Eureka.
- Services can discover other registered services through Eureka.

## 6. Security Architecture

- Spring Security is used to secure APIs.
- JWT is used for authentication.
- BCrypt is used to hash user passwords.
- Role-Based Authorization controls access based on user roles.

## 7. Infrastructure

- Java 21
- Spring Boot
- Spring Cloud
- Netflix Eureka
- Spring Data MongoDB
- MongoDB
- Apache Kafka
- Docker
- Docker Compose
- Maven
- JUnit 5
- Mockito
- Postman
- Swagger / OpenAPI

## 8. Payment Processing

- Payment Service supports MOCK payment processing only.
- No real money transactions are performed.
