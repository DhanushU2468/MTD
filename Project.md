# 🚀 MTDN Platform

A production-ready SaaS training management platform built with **React**, **Spring Boot**, **MySQL**, **Docker**, and **Nginx**, featuring multiple portals with Single Sign-On (SSO), CI/CD, and scalable microservice architecture.

---

## 📌 Project Overview

The MTDN Platform consists of four independent applications integrated into a single production ecosystem.

| Module | Frontend | Backend | Database |
|---------|----------|----------|----------|
| 🌐 Main Website | React + Vite | Spring Boot | MySQL |
| 🎓 Student Portal | React + Vite | Spring Boot | MySQL |
| 👨‍🏫 Trainer Portal | React + Vite | *(Currently Mock Data)* | - |
| 🛠 Admin Portal | React + Vite | Spring Boot | MySQL |

---

# 🌍 Platform Architecture

```
                       Internet
                           │
                    mtdn.co.in
                           │
                    Nginx Reverse Proxy
                           │
 ┌──────────────┬──────────────┬──────────────┬──────────────┐
 │              │              │              │
Website     Student      Trainer        Admin
Frontend    Frontend     Frontend      Frontend
 │              │              │              │
Website     Student       Admin       Admin
Backend     Backend      Backend      Backend
         │
         │
    Shared MySQL Database
         │
       Redis Cache
```

---

# ✨ Features

- Modern React Frontend
- Spring Boot REST APIs
- JWT Authentication
- Email OTP Login
- Role Based Access Control
- Single Sign-On (SSO)
- Dockerized Deployment
- Nginx Reverse Proxy
- HTTPS using Let's Encrypt
- CI/CD using GitHub Actions
- Environment Variable Support
- Production Ready Architecture

---

# 🛠 Tech Stack

## Frontend

- React
- Vite
- TailwindCSS
- React Router
- Axios

## Backend

- Java 17 / Java 21
- Spring Boot 3
- Spring Security
- JWT
- Lombok
- Maven

## Database

- MySQL 8

## Infrastructure

- Docker
- Docker Compose
- Nginx
- Redis
- Certbot

## DevOps

- GitHub Actions
- GitHub
- Linux VPS

---

# 📁 Project Structure

```
MTDN/
│
├── website/
│   ├── frontend/
│   └── backend/
│
├── student/
│   ├── frontend/
│   └── backend/
│
├── trainer/
│   └── frontend/
│
├── admin/
│   ├── frontend/
│   └── backend/
│
├── nginx/
│
├── database/
│
├── docker-compose.yml
│
└── README.md
```

---

# 🌐 Domain Structure

```
https://mtdn.co.in
```

Main Website

```
https://student.mtdn.co.in
```

Student Portal

```
https://trainer.mtdn.co.in
```

Trainer Portal

```
https://admin.mtdn.co.in
```

Admin Portal

---

# 🔐 Authentication

The platform uses **JWT-based authentication**.

After successful login, users are redirected according to their role.

| Role | Redirect |
|-------|-----------|
| Student | student.mtdn.co.in |
| Trainer | trainer.mtdn.co.in |
| Admin | admin.mtdn.co.in |

---

# 🗄 Database

A single shared database named

```
mtdn
```

contains:

- Users
- Students
- Trainings
- Assessments
- Results
- Feedback
- Courses
- Testimonials
- Contact Messages

---

# ⚙ Environment Variables

Example:

```env
DB_URL=jdbc:mysql://localhost:3306/mtdn

DB_USERNAME=root

DB_PASSWORD=password

JWT_SECRET=your-secret

JWT_EXPIRATION=86400000

MAIL_USERNAME=noreply@mtdn.co.in

MAIL_PASSWORD=password

VITE_API_URL=http://localhost:8080/api
```

---

# 🐳 Docker

Build

```bash
docker compose build
```

Start

```bash
docker compose up -d
```

Stop

```bash
docker compose down
```

---

# 🚀 Deployment

Production deployment includes

- Docker
- Docker Compose
- Nginx Reverse Proxy
- SSL Certificates
- GitHub Actions
- VPS Hosting

---

# 🔄 CI/CD

Every push to the **main** branch automatically:

- Pulls latest code
- Builds Docker images
- Restarts updated services
- Keeps other services running

---

# 🔒 Security

- Environment Variables
- JWT Authentication
- HTTPS
- Firewall
- Role Based Authorization
- No Hardcoded Secrets

---

# 📋 Development Roadmap

## Phase 1

- Externalize Secrets
- Add README
- Add Docker Support

## Phase 2

- GitHub Repository Setup

## Phase 3

- Dockerization

## Phase 4

- Database Unification

## Phase 5

- JWT Single Sign-On

## Phase 6

- Website Integration

## Phase 7

- Docker Compose Orchestration

## Phase 8

- VPS Deployment

## Phase 9

- Nginx & SSL

## Phase 10

- GitHub Actions CI/CD

## Phase 11

- DNS Configuration

## Phase 12

- Production Testing

---

# ✅ Verification Checklist

- [ ] All Docker containers running
- [ ] Website accessible
- [ ] Student Portal working
- [ ] Trainer Portal working
- [ ] Admin Portal working
- [ ] JWT Login working
- [ ] HTTPS enabled
- [ ] Database connected
- [ ] CI/CD successful

---

# 👨‍💻 Author

**MTDN Development Team**

Built using

- React
- Spring Boot
- Docker
- MySQL
- Nginx
- GitHub Actions

---

# 📄 License

This project is proprietary and intended for internal use by the MTDN Platform.
