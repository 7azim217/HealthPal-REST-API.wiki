# HealthPal API – Project Overview

##  Project Mission
HealthPal is a digital healthcare platform built to support Palestinians facing collapsed or inaccessible healthcare systems due to conflict, mobility restrictions, and infrastructure damage. The platform connects **patients**, **doctors**, **donors**, **NGOs**, and **admins** through a secure, low-bandwidth-optimized RESTful API.

##  API Organization
The codebase is **modular and feature-driven**. Each of the 6 core features is isolated in its own set of files:
- `/consultations` → Remote medical consultations
- `/treatments` → Medical sponsorship + transparency
- `/medications` → Medicine & equipment coordination
- `/alerts` → Public health alerts
- `/mental-health` → Anonymous trauma support
- `/missions` → NGO medical missions

This structure ensures **separation of concerns**, **easy testing**, and **clear ownership** per feature.

##  Technology Choices

### Why Node.js + Express?
| Factor | Justification |
|-------|---------------|
| **Scalability** | Non-blocking I/O handles high concurrency during emergencies |
| **Low-Bandwidth Focus** | Lightweight JSON responses ideal for Gaza/West Bank connectivity |
| **Development Speed** | JavaScript full-stack + npm ecosystem enabled rapid MVP delivery |
| **Maintainability** | Clean MVC structure (`routes` → `controllers` → `models`) |

### Why MySQL?
- **Mandatory** per project requirements
- **ACID compliance** ensures data integrity for donations and medical records
- **Cloud-ready** (AWS RDS, Render, Railway)

>  **Security & Privacy** are built-in: JWT auth, role-based access, `consent_given` flags, and anonymous chats.