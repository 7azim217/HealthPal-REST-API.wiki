# API Documentation – Swagger & Developer Guide

##  Live Swagger UI
All endpoints are **fully documented and interactive** in Swagger UI:
- **Local**: `http://localhost:3000/api-docs`
- **Production**: ` https://devona-unadjunctive-kaylin.ngrok-free.dev `

>  Swagger is auto-generated from JSDoc comments using `swagger-jsdoc` and `swagger-ui-express`.

##  How to Use the API

### 1. Authentication
- **Register**: `POST /auth/register`  
  ```json
  { "name": "Ahmad", "email": "a@example.com", "password": "123", "role": "patient" }
* Login: POST /auth/login → returns JWT token
* Use Token: Add header to all protected requests: Authorization: Bearer <your_jwt_token>
### 2. Key Endpoints by Feature
| Feature | Endpoint | Method | Access | Description |
|--------|----------|--------|--------|-------------|
| **Consultations** | `/consultations` | POST | Patient | Book with `mode: "audio"` for low bandwidth |
| **Treatments** | `/treatments` | GET | Public | List active medical needs |
| **Donate** | `/treatments/donations` | POST | Donor | Fund a treatment |
| **Transparency** | `/treatments/1/transparency` | GET | Public | See donor names, receipts, funding |
| **Medicine** | `/medications/available` | GET | Public | View inventory |
| **Mental Health** | `/mental-health/chat` | POST | Authenticated | Start anonymous session |
| **Alerts** | `/alerts?region=gaza` | GET | Public | Localized health alerts |
| **Missions** | `/missions` | POST | NGO | Create surgical mission |
### 3. Try It Yourself
1. Open Swagger UI
2. Click “Authorize” → paste your JWT
3. Expand any endpoint → “Try it out”
4. Execute → see real response!
