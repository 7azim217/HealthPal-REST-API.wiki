# Testing Report – Strategy & Execution

##  Testing Approach
We used **manual, scenario-based testing** via **Swagger UI** during development, validated against **MySQL Workbench** for data integrity. This ensured rapid feedback while covering all critical paths.

>  Automated tests (Jest + Supertest) are planned for future iterations.

##  Test Coverage by Feature

### Authentication & Roles
-  Patient/doctor/donor registration with valid roles
-  JWT token issuance and validation
-  `403 Forbidden` for role mismatches (e.g., donor trying to create treatment)

### Feature 1: Consultations
-  Patient books consultation → `needs_translation: true` if languages differ
-  `mode: "audio"` accepted; invalid modes rejected
-  Doctor updates status → only their consultations

### Feature 2: Medical Sponsorship
-  Treatment creation with `consent_given`
-  Donation → `funded_amount` increases; status → `"funded"` when goal met
-  Transparency report shows donor names, amounts, receipts

### Feature 3: Medication
-  Patient requests medicine → `status: "pending"`
-  NGO fulfills → `quantity` decreases; status → `"fulfilled"`
-  Out-of-stock items not requestable

### Feature 4: Health Alerts
-  Admin creates alert → appears in public list
-  `GET /alerts?region=gaza` → filtered results

### Feature 5: Mental Health
-  Patient starts chat → `is_anonymous: true`
-  Doctor replies → `sender_role: "counselor"`
-  Only participants can view transcript

### Feature 6: Medical Missions
-  NGO creates mission → appears in public list
-  Patient requests appointment → `status: "pending"`

##  Error Handling Verified
| Error | Test Case | Result |
|------|---------|--------|
| `400` | Missing `email` in register | Rejected |
| `401` | Invalid JWT token | `401 Unauthorized` |
| `403` | Donor tries to fulfill medicine | `403 Forbidden` |
| `404` | Get non-existent treatment | `404 Not Found` |
| `500` | Simulated DB error | Logged internally; generic client message |

##  Tools Used
- **Swagger UI**: Primary testing interface (interactive, real-time)
- **MySQL Workbench**: Verified data consistency (e.g., `funded_amount`, `quantity`)
- **Postman**: Secondary validation for complex flows
- **Console Logs**: Debugging during development (`console.error` in controllers)

