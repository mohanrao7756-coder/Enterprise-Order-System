# Enterprise-Order-System

Architecture
Microservices: User, Order, Payment, Inventory
API Gateway with routing
Event-driven using Kafka


API Contracts
POST /orders -> creates order
POST /payments -> processes payment
GET /orders/{id} -> fetch order


DB Schema
Orders(id, user_id, status, total)
Payments(id, order_id, status)
Sequence Flow

User -> API Gateway -> Order Service
Order -> Kafka -> Payment Service
Payment -> Kafka -> Order nnnnn
Failure Handling

Retry with exponential backoff
Circuit breaker
Saga rollback

Author by
Mohan
Java Developer.
