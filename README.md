# 🏢 COHRUS — Enterprise HRMS System

> A full-stack Human Resource Management System built for enterprise-scale employee lifecycle management, automated payroll processing, and structured job rotation workflows.

🌐 **Live Demo:** [https://staging-hrms.tecbrix.cloud/](https://staging-hrms.tecbrix.cloud/)

---

## 📸 Screenshots

### Login & Dashboard
![Login Screen](docs/screenshots/login.png)
*Secure JWT-based login with role detection*

![HR Dashboard](docs/screenshots/dashboard.png)
*HR Manager dashboard — employee overview, payroll status, pending requests*

### Employee Management
![Employee List](docs/screenshots/employees.png)
*Searchable, filterable employee records with bulk actions*

![Employee Profile](docs/screenshots/employee-profile.png)
*Full employee profile — personal info, documents, payroll history*

### Payroll
![Payroll Run](docs/screenshots/payroll.png)
*Monthly payroll run — salary breakdown, deductions, batch processing*

### Job Rotation
![Rotation Workflow](docs/screenshots/rotation.png)
*Multi-step job rotation approval flow with status timeline*

> 📷 **To add screenshots:** Take screenshots of your live site and save them in `docs/screenshots/` folder in this repo.

---

## 📌 Project Overview

**COHRUS** is a confidential enterprise client project built to digitize and automate core HR operations. It handles everything from employee onboarding to payroll runs and internal job transfers — all within a role-based, secure environment.

> ⚠️ **Note:** Source code is private due to client confidentiality. This repository contains documentation, architecture overview, and technical references only.

---

## ✨ Features

### 👥 Employee Management
- Full employee lifecycle: onboarding, profile management, offboarding
- Department and role assignment
- Document upload and management
- Search, filter, and export employee records

### 💰 Payroll Engine
- Automated monthly salary calculation
- Tax deductions, allowances, and bonus handling
- Batch payroll processing for bulk runs
- PDF payslip generation and download
- Manual override with real-time recalculation

### 🔄 Job Rotation Workflow
- Multi-step approval flow: Employee Request → Manager Review → HR Approval
- State machine-based status tracking (Pending → Under Review → Approved / Rejected)
- Email/in-app notifications at each stage
- Visual timeline for request tracking
- Audit trail for all rotation decisions

### 🔐 Authentication & Authorization
- JWT-based authentication
- Role-Based Access Control (RBAC)
- Three roles: **Admin**, **HR Manager**, **Employee**
- Protected routes with conditional UI rendering

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────┐
│                  Frontend                    │
│         React.js + Tailwind CSS              │
│    (Role-based views, Dashboards, Forms)     │
│         https://staging-hrms.tecbrix.cloud  │
└───────────────────┬─────────────────────────┘
                    │ HTTP / REST API
┌───────────────────▼─────────────────────────┐
│                  Backend                     │
│           Django + Django REST Framework     │
│              Running on port :8000           │
│    (REST APIs, Business Logic, Auth)         │
└───────────────────┬─────────────────────────┘
                    │
┌───────────────────▼─────────────────────────┐
│                 Database                     │
│              PostgreSQL                      │
│  (Employees, Payroll, Rotations, Audit)      │
└─────────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

### Backend
| Technology | Purpose |
|---|---|
| Python + Django | Web framework |
| Django REST Framework | REST API layer |
| PostgreSQL | Primary relational database |
| SimpleJWT | JWT authentication tokens |
| Celery + Redis | Async tasks & scheduled payroll jobs |
| Django CORS Headers | Cross-origin requests from frontend |
| Gunicorn | Production WSGI server |

### Frontend
| Technology | Purpose |
|---|---|
| React.js | UI framework |
| Redux Toolkit | Global state management |
| Tailwind CSS | Styling |
| Axios | API communication |
| React Router v6 | Navigation + protected routes |
| Chart.js | Payroll & HR analytics charts |
| React PDF | Payslip generation/preview |

---

## 🗄️ Database Schema (Overview)

```
employees
├── id, full_name, email, phone
├── department_id (FK)
├── designation, joining_date
└── status (active / inactive)

departments
├── id, name, manager_id (FK)

payroll_runs
├── id, employee_id (FK), month, year
├── basic_salary, allowances, deductions
├── net_salary, status, generated_at

rotation_requests
├── id, employee_id (FK), from_dept, to_dept
├── reason, requested_at
└── status (pending / under_review / approved / rejected)

users
├── id, employee_id (FK), role
└── password_hash, last_login
```

---

## 🔑 Role-Based Access

| Feature | Admin | HR Manager | Employee |
|---|:---:|:---:|:---:|
| View all employees | ✅ | ✅ | ❌ |
| Edit employee records | ✅ | ✅ | ❌ |
| Run payroll | ✅ | ✅ | ❌ |
| View own payslip | ✅ | ✅ | ✅ |
| Submit rotation request | ✅ | ✅ | ✅ |
| Approve rotation requests | ✅ | ✅ | ❌ |
| Manage user roles | ✅ | ❌ | ❌ |

---

## 📂 Project Structure

```
hrms-system/
├── backend/                    # Django project
│   ├── config/                 # settings.py, urls.py, wsgi.py
│   ├── employees/              # Employee app (models, views, serializers)
│   ├── payroll/                # Payroll engine app
│   ├── rotations/              # Job rotation workflow app
│   ├── accounts/               # Auth, JWT, user roles
│   ├── utils/                  # Helpers, validators
│   ├── requirements.txt
│   └── manage.py
│
├── frontend/                   # React project
│   ├── src/
│   │   ├── components/         # Reusable UI components
│   │   ├── pages/              # Route-level page components
│   │   ├── store/              # Redux slices
│   │   ├── hooks/              # Custom React hooks
│   │   ├── services/           # Axios API calls
│   │   └── App.jsx
│   └── public/
│
├── docs/
│   └── screenshots/            # UI screenshots for README
│
└── README.md
```

---

## 🚀 Local Setup

> Full setup requires access to the private repository and environment credentials.

### Backend (Django)

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # Configure DB, secret key, etc.
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver 8000
```

### Frontend (React)

```bash
cd frontend
npm install
cp .env.example .env            # Set REACT_APP_API_URL
npm start
```

### Environment Variables

**Backend `.env`**
```env
SECRET_KEY=your_django_secret_key
DEBUG=False
ALLOWED_HOSTS=localhost,staging-hrms.tecbrix.cloud

DATABASE_URL=postgresql://user:password@localhost:5432/hrms_db

CORS_ALLOWED_ORIGINS=http://localhost:3000,https://staging-hrms.tecbrix.cloud

EMAIL_HOST=smtp.example.com
EMAIL_HOST_USER=your@email.com
EMAIL_HOST_PASSWORD=your_password

REDIS_URL=redis://localhost:6379/0
```

**Frontend `.env`**
```env
REACT_APP_API_URL=http://localhost:8000/api
```

---

## 🌐 API Endpoints (Overview)

```
Auth
  POST   /api/auth/login/
  POST   /api/auth/token/refresh/

Employees
  GET    /api/employees/
  POST   /api/employees/
  GET    /api/employees/:id/
  PUT    /api/employees/:id/
  DELETE /api/employees/:id/

Payroll
  GET    /api/payroll/
  POST   /api/payroll/run/           ← Trigger batch payroll
  GET    /api/payroll/payslip/:id/   ← Download PDF

Rotations
  GET    /api/rotations/
  POST   /api/rotations/
  PATCH  /api/rotations/:id/status/  ← Approve / Reject
```

---

## 📊 Key Technical Decisions

- **Django REST Framework** — Used DRF's `ModelViewSet` and `Serializer` classes for rapid, consistent API development with built-in validation.
- **SimpleJWT** — Stateless JWT tokens for scalable auth; refresh token rotation for security.
- **State Machine for Rotations** — Finite state machine pattern for rotation request status transitions to ensure predictable, auditable workflow states.
- **Celery for Payroll Jobs** — Async monthly payroll processing to avoid blocking API responses for bulk employee sets.
- **RBAC at API Layer** — Role checks enforced server-side via DRF `permission_classes`, not just frontend guards.
- **Normalized Schema** — Payroll records kept separate from employee records to preserve historical data integrity.

---



---

## ⚖️ License

This project was developed for a private client. All rights reserved. No part of this codebase may be reproduced or distributed without prior written consent.
