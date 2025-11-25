# System Architecture & Design Decisions

##  Layered Architecture
HealthPal follows a clean, layered design:
* [Client Apps (Web/Mobile)]
* ↓ (HTTPS + JWT)
* [Express.js Routes] → Define endpoints (e.g., POST /consultations)
* ↓
* [Controllers] → Business logic, validation, error handling
* ↓
* [Models (Sequelize)] → MySQL interactions, associations
* ↓
* [MySQL Database] → ACID-compliant storage

##  Core Design Principles

### 1. Role-Based Access Control (RBAC)
- 5 roles: `patient`, `doctor`, `donor`, `ngo`, `admin`
- Middleware `authorize('patient')` enforces permissions
- Example: Only `ngo` can fulfill medicine requests

### 2. Privacy by Design
- `consent_given` in `Treatment` model: Medical details only shared with explicit consent
- `is_anonymous: true` in mental health chats: Protects user identity
- Passwords hashed with `bcrypt` (salt rounds = 12)

### 3. Error Handling & Logging
- Global error middleware:
  - Logs full stack trace **server-side**
  - Returns generic message **to client** (no leaks)
- HTTP status codes used semantically:
  - `400`: Bad request (missing fields)
  - `401`: Unauthorized (invalid token)
  - `403`: Forbidden (wrong role)
  - `404`: Not found
  - `500`: Server error

### 4. Low-Bandwidth Optimization
- Consultation `mode`: `audio` or `chat` for poor connectivity
- Minimal JSON payloads
- No heavy frontend logic required

##  Security Summary
- JWT authentication (1-day expiry)
- CORS restricted to trusted origins
- All user input validated in controllers
- No raw SQL — Sequelize prevents injection