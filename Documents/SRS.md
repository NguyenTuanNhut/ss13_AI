# Software Requirements Specification (SRS) — TechNova Smart E-Shop

Version: 1.0

1. Introduction

1.1 Purpose
This SRS describes the Smart E-Shop web service for TechNova. It specifies functional and non-functional requirements, use cases and data model.

1.2 Scope
An e-commerce backend API to support customer browsing, cart, orders and an Admin area for staff and managers. API must scale, be secure (JWT) and follow RBAC rules.

2. Overall Description

2.1 Actors
- Customer: browse products, register, login, create orders.
- Staff: manage products (add/update/delete).
- Manager: manage users/roles and view reports.
- System Administrator: deploy and maintain DB and servers.

3. Specific Requirements

3.1 Functional Requirements (FR)
- FR1: Customers can register and login.
- FR2: Anyone can GET /api/v1/public/products.
- FR3: Authenticated Staff/Manager can access /api/v1/admin/products (CRUD).
- FR4: Only Manager can access /api/v1/admin/users.
- FR5: Orders and Order_Items management (create/order history) — API endpoints to place orders.

3.2 Non-functional Requirements (NFR)
- NFR1: Security — JWT authentication, passwords hashed (BCrypt). 401/403 responses in JSON.
- NFR2: Performance — use LAZY fetching and EntityGraph to avoid N+1 queries.
- NFR3: Scalability — stateless JWT tokens and DB optimized for many concurrent users.

4. Data Model (ERD)

Mermaid ERD (can be rendered with Mermaid):

```mermaid
erDiagram
    USERS ||--o{ USER_ROLES : has
    ROLES ||--o{ USER_ROLES : has
    USERS ||--o{ ORDERS : places
    ORDERS ||--o{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : referenced_in

    USERS {
      long id PK
      string username
      string password
      string fullName
    }
    ROLES {
      long id PK
      string name
    }
    PRODUCTS {
      long id PK
      string name
      decimal price
      int stock
    }
    ORDERS {
      long id PK
      long user_id FK
      timestamp createdAt
    }
    ORDER_ITEMS {
      long id PK
      long order_id FK
      long product_id FK
      int quantity
    }
```

5. Use Cases (summary)
- UC1: Register — Customer provides username/password -> system creates user with ROLE_CUSTOMER.
- UC2: Login — returns JWT token with roles.
- UC3: Browse products — public endpoint returning product list.
- UC4: Manage products — Staff/Manager perform CRUD via /api/v1/admin/products.
- UC5: Manage users — Manager can list and assign roles via /api/v1/admin/users.

6. Appendix — Mermaid Use Case diagram

```mermaid
usecaseDiagram
    actor Customer
    actor Staff
    actor Manager
    Customer --> (Register)
    Customer --> (Login)
    Customer --> (Browse Products)
    Staff --> (Manage Products)
    Manager --> (Manage Users)
    Manager --> (View Reports)
```

---

This SRS is a working document and should be refined after stakeholder review. Export to PDF/Word for submission.

