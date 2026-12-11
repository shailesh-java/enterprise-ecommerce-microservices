
# Enterprise E-Commerce & Order Management System

## 1. Project Introduction

The Enterprise E-Commerce & Order Management System
is a backend application developed using Java 21,
Spring Boot, MongoDB, and Microservices Architecture.

The system allows customers to register, log in,
browse products, manage shopping carts, place orders,
make payments, and track their orders.

Administrators can manage products and inventory.

The application is designed using independent
microservices that communicate through REST APIs
and asynchronous messaging.

## 2. Project Objective

The main objective is to build a scalable, secure,
maintainable, and industry-level backend application.

This project demonstrates real-world Java backend
development and enterprise software engineering practices.

## 3. Technology Stack

### Programming Language
- Java 21

### Backend Framework
- Spring Boot
- Spring Framework
- Spring Security
- Spring Data MongoDB

### Microservices Technologies
- Spring Cloud
- Netflix Eureka
- Spring Cloud Gateway
- OpenFeign

### Database
- MongoDB

### Messaging System
- Apache Kafka

### Security
- JWT Authentication
- Password Encryption
- Role-Based Authorization

### Testing
- JUnit 5
- Mockito
- Postman

### DevOps and Build Tools
- Docker
- Docker Compose
- Maven
- Git
- GitHub

### API Documentation
- Swagger / OpenAPI

## 4. Functional Requirements

### 4.1 Authentication
- User Registration
- User Login
- JWT Authentication
- Password Encryption
- Role-Based Authorization
- Admin and Customer Roles

### 4.2 User Management
- Create User Profile
- View User Details
- Update User Profile
- Manage User Information

### 4.3 Product Management
- Add Product
- Update Product
- Delete Product
- Get All Products
- Search Products
- Filter Products
- Pagination
- Sorting

### 4.4 Cart Management
- Add Product to Cart
- Remove Product from Cart
- Update Product Quantity
- View Shopping Cart
- Calculate Total Amount

### 4.5 Order Management
- Place Order
- Get Order Details
- Cancel Order
- View Order History
- Track Order Status

### 4.6 Inventory Management
- Manage Product Stock
- Check Available Stock
- Reduce Stock After Order
- Restore Stock After Cancellation
- Prevent Overselling

### 4.7 Payment Management
- Initiate Mock Payment
- Check Payment Status
- Handle Payment Failure
- Simulate Refund

### 4.8 Notification Management
- Order Confirmation Email
- Payment Success Email
- Payment Failure Email

### 4.9 Advanced Features
- Kafka Event-Driven Communication
- Centralized Exception Handling
- Request Validation
- Application Logging
- Distributed Tracing
- Unit Testing
- Integration Testing
- API Documentation
- Docker Deployment

## 5. Non-Functional Requirements

### 5.1 Security
- Secure REST APIs
- JWT Token Validation
- Password Hashing
- Role-Based Access Control
- Sensitive Data Protection

### 5.2 Performance
- Efficient Database Queries
- Pagination for Large Data
- Optimized API Responses
- Support Concurrent Requests

### 5.3 Scalability
- Independent Microservices
- Independent Service Deployment
- Horizontal Scaling Support

### 5.4 Reliability
- Proper Exception Handling
- Service Failure Management
- Retry Mechanism Where Appropriate
- Prevent Duplicate Order Processing

### 5.5 Maintainability
- Clean Code
- Layered Architecture
- Reusable Components
- Proper Documentation
- Automated Testing

### 5.6 Monitoring
- Application Logging
- Distributed Tracing
- Health Check Endpoints

## 6. Microservices Architecture

The application consists of the following microservices:

### 6.1 API Gateway Service
- Acts as the single entry point.
- Routes client requests to appropriate services.
- Handles gateway-level request processing.

### 6.2 Service Discovery Service
- Uses Netflix Eureka.
- Registers available microservices.
- Helps services discover each other.

### 6.3 Authentication Service
- Handles user registration and login.
- Generates JWT tokens.
- Validates authentication credentials.

### 6.4 User Service
- Manages user profiles.
- Updates and retrieves user information.

### 6.5 Product Service
- Manages product information.
- Supports search, filtering and pagination.

### 6.6 Inventory Service
- Manages product stock.
- Checks stock availability.
- Prevents overselling.

### 6.7 Cart Service
- Manages customer shopping carts.
- Updates product quantities.
- Calculates cart totals.

### 6.8 Order Service
- Creates customer orders.
- Tracks order status.
- Handles order cancellation.

### 6.9 Payment Service
- Handles mock payment processing.
- Tracks payment status.
- Simulates refunds.

### 6.10 Notification Service
- Sends order confirmation emails.
- Sends payment notifications.
- Consumes relevant Kafka events.

## 7. Service Communication

The microservices communicate using two primary approaches.

### 7.1 Synchronous Communication
- REST APIs are used for direct service communication.
- OpenFeign is used to simplify HTTP communication.
- Services receive responses from other services.

Example:
- Order Service communicates with Inventory Service.
- Order Service communicates with Payment Service.

### 7.2 Asynchronous Communication
- Apache Kafka is used for event-driven communication.
- Services publish and consume events.
- Services do not need to wait for every event consumer to finish.

Example Events:
- OrderCreatedEvent
- PaymentSuccessEvent
- PaymentFailedEvent
- OrderCancelledEvent

### 7.3 Communication Rules
- Services must not directly access another service's database.
- Each service owns its business data.
- Service communication must use APIs or messaging.
- Important events should be processed safely.

## 8. Database Architecture

### 8.1 Database Technology
- MongoDB
- Spring Data MongoDB
- MongoDB Compass for database visualization (optional)

### 8.2 Database per Service

Each microservice owns and manages its own database.

Planned database separation:

| Microservice | Database |
|---|---|
| Authentication Service | ecommerce_auth_db |
| User Service | ecommerce_user_db |
| Product Service | ecommerce_product_db |
| Inventory Service | ecommerce_inventory_db |
| Cart Service | ecommerce_cart_db |
| Order Service | ecommerce_order_db |
| Payment Service | ecommerce_payment_db |
| Notification Service | ecommerce_notification_db |

### 8.3 Database Rules
- Each service manages its own data.
- Services must not directly access another service's database.
- Data must be validated before storage.
- Sensitive information must be protected.
- Database credentials must not be committed to GitHub.

### 8.4 Data Management
- Use MongoDB Documents and Collections.
- Use appropriate indexes for frequently searched fields.
- Use pagination for large result sets.
- Maintain proper relationships using IDs and references where appropriate.

## 9. Security Architecture

### 9.1 Authentication
- Users must register before accessing protected features.
- Users must log in using valid credentials.
- Authentication Service generates JWT access tokens.
- Protected APIs require valid JWT tokens.

### 9.2 Password Security
- Passwords must never be stored in plain text.
- Use BCrypt password hashing.
- Never expose passwords in API responses or logs.

### 9.3 Role-Based Authorization

Supported Roles:

- ROLE_CUSTOMER
- ROLE_ADMIN

Customer Permissions:
- View Products
- Manage Own Cart
- Place Orders
- View Own Order History

Admin Permissions:
- Add Products
- Update Products
- Delete Products
- Manage Inventory
- View Administrative Information

### 9.4 JWT Security
- Validate JWT signatures.
- Check token expiration.
- Verify user identity and roles.
- Reject invalid or expired tokens.

### 9.5 Security Best Practices
- Store secrets in environment variables.
- Never upload passwords or secrets to GitHub.
- Validate all incoming requests.
- Protect sensitive customer information.
- Use HTTPS in production.

## 10. Order and Payment Workflow

### 10.1 Order Placement

1. Customer selects products.
2. Customer adds products to the cart.
3. Customer requests order placement.
4. Order Service validates the order.
5. Inventory Service checks product availability.
6. Available stock is reserved or reduced safely.
7. Order Service initiates payment.
8. Payment Service processes a mock payment.
9. Payment result is recorded.
10. Order status is updated.
11. Order events are published through Kafka.
12. Notification Service sends an order confirmation email.

### 10.2 Order Status

Supported Order Statuses:

- PENDING
- CONFIRMED
- PROCESSING
- SHIPPED
- DELIVERED
- CANCELLED
- PAYMENT_FAILED

### 10.3 Payment Status

Supported Payment Statuses:

- INITIATED
- SUCCESS
- FAILED
- REFUNDED

### 10.4 Payment Failure Handling

- Failed payments must be recorded.
- Failed orders must not be marked as confirmed.
- Reserved inventory must be released when appropriate.
- Customers must receive payment failure notifications.

### 10.5 Order Cancellation

- Validate whether cancellation is allowed.
- Update the order status.
- Restore inventory when appropriate.
- Simulate refund processing when payment was successful.
- Publish an order cancellation event.

### 10.6 Mock Payment Gateway

The project will implement a simulated payment gateway.

- No real money will be transferred.
- No real payment credentials will be stored.
- Payment success and failure will be simulated.
- Refund processing will also be simulated.
