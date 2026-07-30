MTDN Platform — Production Deployment & Integration Plan
Goal: Transform 4 separate repositories into a unified, production-ready SaaS platform at mtdn.co.in with subdomain-based microservices, single sign-on, Docker orchestration, and CI/CD.

Current State Analysis
After analyzing all four repositories, here is what we're working with:

Project	Frontend	Backend	Database	Auth	Port
Main Website	React 18 + Vite + TailwindCSS 3	Spring Boot 3.2 (Java 17)	mtdn_db (MySQL)	None	FE: 3000, BE: 8080
Student Portal	React 19 + Vite + TailwindCSS 4	Spring Boot 3.2 (Java 17) + Lombok	mtd_student_portal (MySQL)	JWT + Email OTP	FE: 5173, BE: 8080
Trainer Portal	React 18 + Vite + TailwindCSS 3	⚠️ NO BACKEND (mock data)	None	None	FE: 5173
Admin Portal	React 18 + Vite + TailwindCSS 3	Spring Boot 3.2 (Java 21) + Lombok	mtd_admin (MySQL)	JWT + Spring Security	FE: 5173, BE: 8080
Current Website Routes
/ → Home
/services → Services
/testimonials → Feedback
/contact → Contact
Current Database Schemas (Separate)
Website: Client, ContactSubmission, Course, Faq, SiteSetting, TeamMember, Testimonial
Student Portal: Student, ContactMessage
Admin Portal: Admin, Training, Student, Assessment, Question, Result, TrainerSession, StudentFeedback, TrainerFeedback
WARNING

Credentials are hardcoded in application.properties and application.yml (MySQL passwords, SMTP passwords, JWT secrets). These MUST be externalized to environment variables before any production deployment.

IMPORTANT

The Trainer Portal has NO backend — all data is mocked with setTimeout. A real backend must be built or the Trainer Portal must be integrated into the Admin backend's trainer session module.

User Review Required
IMPORTANT

Decision 1: Trainer Portal Backend The Trainer Portal currently has no backend — all feedback data is mock. Two options:

Option A: Build a new Spring Boot backend for it (more work, cleaner separation)
Option B: Integrate it into the Admin Portal's backend, which already has TrainerSession and TrainerFeedback entities (recommended — avoids code duplication)
IMPORTANT

Decision 2: Domain & Subdomains The plan assumes:

mtdn.co.in → Main Website
student.mtdn.co.in → Student Portal
trainer.mtdn.co.in → Trainer Portal
admin.mtdn.co.in → Admin Portal
api.mtdn.co.in → Shared API Gateway (or separate student-api.mtdn.co.in, etc.)
Do you want one shared API domain (api.mtdn.co.in/student/, api.mtdn.co.in/admin/) or separate API subdomains?

WARNING

Decision 3: Database Unification You currently have 3 separate databases. The plan proposes ONE unified database mtdn. This requires:

Merging the Student entity (exists in both Student Portal and Admin Portal with different schemas)
Resolving column conflicts
Data migration if you have existing production data
Do you have any existing production data that needs migration?

Open Questions
VPS Provider: Have you already purchased a VPS, or do you need a recommendation? (Contabo, DigitalOcean, Hostinger)
Domain DNS: Is mtdn.co.in already registered and do you have access to DNS settings?
Email SMTP: The current config uses lakshmimamatha725@gmail.com for SMTP. Is this the production email, or will you set up a proper business email (e.g., noreply@mtdn.co.in)?
Java Version: Admin Portal uses Java 21 but Student/Website backends use Java 17. Should we standardize to Java 21 for all?
Proposed Changes
PHASE 1 — Repository Cleanup & Secret Externalization
What Changes
Remove hardcoded secrets from all config files and replace with environment variables. Add .env.example files, .gitignore, and README.md to every project.

[MODIFY] 
application.properties
Replace hardcoded credentials with env vars:

diff

-spring.datasource.url=jdbc:mysql://localhost:3306/mtdn_db?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
-spring.datasource.username=root
-spring.datasource.password=12342005MCS@7727
+spring.datasource.url=${DB_URL:jdbc:mysql://localhost:3306/mtdn?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true}
+spring.datasource.username=${DB_USERNAME:root}
+spring.datasource.password=${DB_PASSWORD:}
[MODIFY] 
application.properties
Same pattern — externalize all secrets (DB, JWT, SMTP).

[MODIFY] 
application.yml
Same pattern — already partially done for JWT, complete for DB/SMTP.

[NEW] .env.example for every project
env

# Database
DB_URL=jdbc:mysql://localhost:3306/mtdn?createDatabaseIfNotExist=true
DB_USERNAME=root
DB_PASSWORD=your_password
# JWT
JWT_SECRET=your-256-bit-secret
JWT_EXPIRATION=86400000
# SMTP
MAIL_USERNAME=noreply@mtdn.co.in
MAIL_PASSWORD=your_app_password
# Frontend
VITE_API_URL=http://localhost:8080/api
[NEW] .gitignore (standardized across all projects)
gitignore

node_modules/
dist/
target/
.env
*.class
*.jar
.idea/
.vscode/
PHASE 2 — GitHub Repository Setup
Create 4 GitHub repositories under your organization:


github.com/mtdn-org/mtdn-website
github.com/mtdn-org/mtdn-student
github.com/mtdn-org/mtdn-trainer
github.com/mtdn-org/mtdn-admin
For each repository:

bash

# Example for main website
cd MTDn-Website-main
git init
git remote add origin https://github.com/mtdn-org/mtdn-website.git
git add .
git commit -m "Initial commit: MTDN Main Website"
git branch -M main
git push -u origin main
Each repo must contain:

Dockerfile (frontend)
Dockerfile.backend (backend, if applicable)
docker-compose.yml (for local development)
README.md
.env.example
.gitignore
PHASE 3 — Dockerization
[NEW] Website Frontend Dockerfile
dockerfile

# MTDn-Website-main/Dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
[NEW] Website Frontend nginx.conf
nginx

server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;
    # Handle React Router (SPA)
    location / {
        try_files $uri $uri/ /index.html;
    }
    # API proxy to backend
    location /api/ {
        proxy_pass http://website-backend:8080/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
    # Gzip compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml;
}
[NEW] Website Backend Dockerfile
dockerfile

# MTDn-Website-main/backend/Dockerfile
FROM eclipse-temurin:17-jdk-alpine AS builder
WORKDIR /app
COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
RUN chmod +x mvnw && ./mvnw dependency:go-offline -B
COPY src ./src
RUN ./mvnw clean package -DskipTests -B
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
[NEW] Student Portal Frontend Dockerfile
Same pattern as website, but with TailwindCSS v4 Vite plugin support.

[NEW] Student Backend Dockerfile
Same pattern as website backend.

[NEW] Admin Frontend Dockerfile
Same pattern as website frontend.

[NEW] Admin Backend Dockerfile
dockerfile

# Uses Java 21 (Admin backend requirement)
FROM eclipse-temurin:21-jdk-alpine AS builder
# ... same pattern
[NEW] Trainer Portal Dockerfile
Frontend-only (static SPA served by Nginx). No backend container needed.

PHASE 4 — Unified Database
[NEW] database/init.sql — Unified schema
Instead of 3 separate databases, ONE database mtdn with all tables:

sql

CREATE DATABASE IF NOT EXISTS mtdn;
USE mtdn;
-- ========== WEBSITE TABLES ==========
-- (From MTDn-Website-main: Client, ContactSubmission, Course, Faq, SiteSetting, TeamMember, Testimonial)
-- ========== USER & AUTH TABLES ==========
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    full_name VARCHAR(255) NOT NULL,
    phone VARCHAR(20),
    role ENUM('STUDENT', 'TRAINER', 'ADMIN') NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
-- ========== ADMIN PORTAL TABLES ==========
-- (From MTDN-Admin-portal: Training, Assessment, Question, Result, TrainerSession, StudentFeedback, TrainerFeedback)
-- ========== STUDENT PORTAL TABLES ==========
-- (Merged Student entity: student profile + training_students mapping)
-- JPA/Hibernate will auto-create tables with ddl-auto=update
-- This init script ensures the database exists and sets permissions
NOTE

Since all backends use spring.jpa.hibernate.ddl-auto=update, the tables will be auto-created when each backend starts. The key change is pointing ALL backends to the SAME database mtdn instead of separate databases.

Database changes required:

diff

# Website backend
-spring.datasource.url=jdbc:mysql://localhost:3306/mtdn_db
+spring.datasource.url=${DB_URL:jdbc:mysql://mysql:3306/mtdn}
# Student backend
-spring.datasource.url=jdbc:mysql://localhost:3306/mtd_student_portal
+spring.datasource.url=${DB_URL:jdbc:mysql://mysql:3306/mtdn}
# Admin backend
-url: jdbc:mysql://localhost:3306/mtd_admin
+url: ${DB_URL:jdbc:mysql://mysql:3306/mtdn}
PHASE 5 — JWT Single Sign-On
Current State
Student Portal: Has its own JWT auth (app.jwt.secret in properties)
Admin Portal: Has its own JWT + Spring Security
Website: No auth
Trainer Portal: No auth (mock data)
Target State
All services share the same JWT secret so tokens are valid across all backends.


User → Login Page (mtdn.co.in/login)
  → Backend validates credentials
  → Returns JWT with { userId, email, role: "STUDENT"|"TRAINER"|"ADMIN" }
  → Frontend stores JWT in httpOnly cookie (or localStorage)
  → Redirects based on role:
      STUDENT → student.mtdn.co.in/dashboard
      TRAINER → trainer.mtdn.co.in/feedback
      ADMIN   → admin.mtdn.co.in/
Shared JWT Configuration:

properties

# Same secret in ALL backend application.properties
app.jwt.secret=${JWT_SECRET:MTDNPlatformSharedJWTSecretKey2026ProductionReadySecureKey}
app.jwt.expiration=${JWT_EXPIRATION:86400000}
Frontend: Shared Auth Cookie Set JWT cookie with domain=.mtdn.co.in so it's readable by all subdomains:

javascript

// After login API returns token
document.cookie = `token=${jwt}; domain=.mtdn.co.in; path=/; secure; samesite=lax; max-age=86400`;
PHASE 6 — Website Integration (Main Webpage Changes)
[MODIFY] 
Header.jsx
Add Login button and portal links to the navigation:

diff

 const NAV_LINKS = [
   { to: '/', label: 'Home' },
   { to: '/services', label: 'Services' },
   { to: '/testimonials', label: 'Feedback' },
   { to: '/contact', label: 'Contact' },
+  { to: '/login', label: 'Login' },
 ]
Add a Login/Dashboard dropdown in the CTA area:

jsx

{/* Replace "Start Training" with Login */}
<Link to="/login" className="px-4 py-2 rounded-full bg-gradient-to-r from-[#FF6A00] to-[#E55A00] text-white text-sm font-medium hover:shadow-lg transition-all duration-200">
  Login / Dashboard
</Link>
[MODIFY] 
App.jsx
Add login route:

diff

+import Login from './pages/Login.jsx'
+
 <Routes>
   <Route path="/" element={<Home />} />
   <Route path="/services" element={<Services />} />
   <Route path="/testimonials" element={<Testimonials />} />
   <Route path="/contact" element={<Contact />} />
+  <Route path="/login" element={<Login />} />
 </Routes>
[NEW] src/pages/Login.jsx
A unified login page with role-based redirect:

jsx

// After successful login:
const { role } = jwtDecode(token);
switch(role) {
  case 'STUDENT': window.location.href = 'https://student.mtdn.co.in/dashboard'; break;
  case 'TRAINER': window.location.href = 'https://trainer.mtdn.co.in/feedback'; break;
  case 'ADMIN':   window.location.href = 'https://admin.mtdn.co.in/'; break;
}
[MODIFY] 
Home.jsx
Add a "Portals" section below the hero:

jsx

<section className="py-20 bg-gray-50">
  <h2>Access Your Portal</h2>
  <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
    <PortalCard title="Student Portal" desc="Take assessments, view results, submit feedback" href="/login" />
    <PortalCard title="Trainer Portal" desc="Submit session feedback and track training progress" href="/login" />
    <PortalCard title="Admin Portal" desc="Manage trainings, students, assessments, and reports" href="/login" />
  </div>
</section>
TIP

All portal cards redirect to /login. After login, the user is automatically sent to the correct portal based on their role. No need for separate portal buttons.

PHASE 7 — Docker Compose (Complete Orchestration)
[NEW] /opt/mtdn/docker-compose.yml
yaml

version: '3.8'
services:
  # ============ DATABASE ============
  mysql:
    image: mysql:8.0
    container_name: mtdn-mysql
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_DATABASE: mtdn
    volumes:
      - mysql_data:/var/lib/mysql
      - ./database/init.sql:/docker-entrypoint-initdb.d/init.sql
    ports:
      - "3306:3306"
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      retries: 5
    networks:
      - mtdn-network
  redis:
    image: redis:7-alpine
    container_name: mtdn-redis
    ports:
      - "6379:6379"
    networks:
      - mtdn-network
  # ============ BACKENDS ============
  website-backend:
    build: ./website/backend
    container_name: mtdn-website-api
    environment:
      DB_URL: jdbc:mysql://mysql:3306/mtdn?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
      DB_USERNAME: root
      DB_PASSWORD: ${DB_ROOT_PASSWORD}
    depends_on:
      mysql:
        condition: service_healthy
    networks:
      - mtdn-network
  student-backend:
    build: ./student/backend
    container_name: mtdn-student-api
    environment:
      DB_URL: jdbc:mysql://mysql:3306/mtdn?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
      DB_USERNAME: root
      DB_PASSWORD: ${DB_ROOT_PASSWORD}
      JWT_SECRET: ${JWT_SECRET}
      MAIL_USERNAME: ${MAIL_USERNAME}
      MAIL_PASSWORD: ${MAIL_PASSWORD}
    depends_on:
      mysql:
        condition: service_healthy
    networks:
      - mtdn-network
  admin-backend:
    build: ./admin/backend
    container_name: mtdn-admin-api
    environment:
      DB_URL: jdbc:mysql://mysql:3306/mtdn?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
      DB_USERNAME: root
      DB_PASSWORD: ${DB_ROOT_PASSWORD}
      JWT_SECRET: ${JWT_SECRET}
      MAIL_USERNAME: ${MAIL_USERNAME}
      MAIL_PASSWORD: ${MAIL_PASSWORD}
    depends_on:
      mysql:
        condition: service_healthy
    networks:
      - mtdn-network
  # ============ FRONTENDS ============
  website-frontend:
    build: ./website/frontend
    container_name: mtdn-website
    depends_on:
      - website-backend
    networks:
      - mtdn-network
  student-frontend:
    build: ./student/frontend
    container_name: mtdn-student
    depends_on:
      - student-backend
    networks:
      - mtdn-network
  trainer-frontend:
    build: ./trainer/frontend
    container_name: mtdn-trainer
    networks:
      - mtdn-network
  admin-frontend:
    build: ./admin/frontend
    container_name: mtdn-admin
    depends_on:
      - admin-backend
    networks:
      - mtdn-network
  # ============ REVERSE PROXY ============
  nginx:
    image: nginx:alpine
    container_name: mtdn-nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
      - ./nginx/conf.d:/etc/nginx/conf.d
      - ./certbot/conf:/etc/letsencrypt
      - ./certbot/www:/var/www/certbot
    depends_on:
      - website-frontend
      - student-frontend
      - trainer-frontend
      - admin-frontend
    networks:
      - mtdn-network
  certbot:
    image: certbot/certbot
    volumes:
      - ./certbot/conf:/etc/letsencrypt
      - ./certbot/www:/var/www/certbot
volumes:
  mysql_data:
networks:
  mtdn-network:
    driver: bridge
PHASE 8 — VPS Setup
Recommended Specs:

Provider	Plan	vCPU	RAM	SSD	Price
Contabo	VPS S	4	8GB	200GB	~₹400/mo
DigitalOcean	Basic	4	8GB	160GB	~₹3,500/mo
Hostinger	KVM 4	4	8GB	200GB	~₹700/mo
Server Setup Script:

bash

#!/bin/bash
# Run as root on fresh Ubuntu 24.04
# 1. Update system
apt update && apt upgrade -y
# 2. Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh
usermod -aG docker $USER
# 3. Install Docker Compose
apt install docker-compose-plugin -y
# 4. Install Git
apt install git -y
# 5. Create project directory
mkdir -p /opt/mtdn
cd /opt/mtdn
# 6. Clone all repos
git clone https://github.com/mtdn-org/mtdn-website.git website
git clone https://github.com/mtdn-org/mtdn-student.git student
git clone https://github.com/mtdn-org/mtdn-trainer.git trainer
git clone https://github.com/mtdn-org/mtdn-admin.git admin
# 7. Create .env file
cat > .env << 'EOF'
DB_ROOT_PASSWORD=YourSecurePassword2026!
JWT_SECRET=MTDNPlatformSharedJWTSecretKey2026ProductionReadySecureKey256Bit
MAIL_USERNAME=noreply@mtdn.co.in
MAIL_PASSWORD=your_smtp_app_password
EOF
# 8. Setup firewall
ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw enable
# 9. Start everything
docker compose up -d --build
PHASE 9 — Nginx Reverse Proxy Configuration
[NEW] nginx/conf.d/mtdn.conf
nginx

# ========== Main Website ==========
server {
    listen 80;
    server_name mtdn.co.in www.mtdn.co.in;
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }
    location / {
        proxy_pass http://website-frontend:80;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
# ========== Student Portal ==========
server {
    listen 80;
    server_name student.mtdn.co.in;
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }
    location / {
        proxy_pass http://student-frontend:80;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
    location /api/ {
        proxy_pass http://student-backend:8080/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
# ========== Trainer Portal ==========
server {
    listen 80;
    server_name trainer.mtdn.co.in;
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }
    location / {
        proxy_pass http://trainer-frontend:80;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
    # Trainer API goes through Admin backend (shared)
    location /api/ {
        proxy_pass http://admin-backend:8080/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
# ========== Admin Portal ==========
server {
    listen 80;
    server_name admin.mtdn.co.in;
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }
    location / {
        proxy_pass http://admin-frontend:80;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
    location /api/ {
        proxy_pass http://admin-backend:8080/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
SSL Setup (after HTTP works):

bash

# Get SSL certificates for all domains at once
docker compose run --rm certbot certonly --webroot \
  --webroot-path=/var/www/certbot \
  -d mtdn.co.in \
  -d www.mtdn.co.in \
  -d student.mtdn.co.in \
  -d trainer.mtdn.co.in \
  -d admin.mtdn.co.in \
  --email admin@mtdn.co.in \
  --agree-tos --no-eff-email
# Then update nginx.conf to add HTTPS server blocks with:
# ssl_certificate /etc/letsencrypt/live/mtdn.co.in/fullchain.pem;
# ssl_certificate_key /etc/letsencrypt/live/mtdn.co.in/privkey.pem;
Auto-renewal cron:

bash

# Add to crontab
0 0 1 * * docker compose run --rm certbot renew && docker compose exec nginx nginx -s reload
PHASE 10 — CI/CD with GitHub Actions
[NEW] .github/workflows/deploy.yml (same for each repo)
yaml

name: Deploy to Production
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to VPS
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.VPS_HOST }}
          username: ${{ secrets.VPS_USER }}
          key: ${{ secrets.VPS_SSH_KEY }}
          script: |
            cd /opt/mtdn
            
            # Pull latest changes for this repo
            cd ${{ vars.PROJECT_DIR }}
            git pull origin main
            
            # Rebuild and restart only this service
            cd /opt/mtdn
            docker compose up -d --build --no-deps ${{ vars.SERVICE_NAME }}
GitHub Secrets to configure (per repo):

Secret	Value
VPS_HOST	Your server IP
VPS_USER	root or deploy user
VPS_SSH_KEY	SSH private key
GitHub Variables to configure (per repo):

Variable	Website	Student	Trainer	Admin
PROJECT_DIR	website	student	trainer	admin
SERVICE_NAME	website-frontend website-backend	student-frontend student-backend	trainer-frontend	admin-frontend admin-backend
PHASE 11 — DNS Configuration
Add these DNS records at your domain registrar:

Type	Name	Value	TTL
A	@	YOUR_VPS_IP	3600
A	www	YOUR_VPS_IP	3600
A	student	YOUR_VPS_IP	3600
A	trainer	YOUR_VPS_IP	3600
A	admin	YOUR_VPS_IP	3600
PHASE 12 — Production Folder Structure

/opt/mtdn/
│
├── website/                  ← git clone of mtdn-website
│   ├── src/                  ← React frontend source
│   ├── backend/              ← Spring Boot backend
│   │   ├── src/
│   │   └── Dockerfile
│   ├── Dockerfile            ← Frontend Dockerfile
│   └── nginx.conf            ← Frontend Nginx config
│
├── student/                  ← git clone of mtdn-student
│   ├── mtd-student-portal/   ← React frontend
│   │   └── Dockerfile
│   ├── mtd-student-portal-backend/  ← Spring Boot backend
│   │   └── Dockerfile
│   └── nginx.conf
│
├── trainer/                  ← git clone of mtdn-trainer
│   ├── trainer-feedback-system/  ← React frontend (no backend)
│   │   └── Dockerfile
│   └── nginx.conf
│
├── admin/                    ← git clone of mtdn-admin
│   ├── frontend/             ← React frontend
│   │   └── Dockerfile
│   ├── backend/              ← Spring Boot backend
│   │   └── Dockerfile
│   └── nginx.conf
│
├── nginx/                    ← Reverse proxy config
│   ├── nginx.conf
│   └── conf.d/
│       └── mtdn.conf
│
├── database/                 ← DB initialization
│   └── init.sql
│
├── certbot/                  ← SSL certificates
│   ├── conf/
│   └── www/
│
├── docker-compose.yml        ← Orchestration
├── .env                      ← Environment variables (NOT in git)
└── deploy.sh                 ← Helper deployment script
Execution Order (Step-by-Step)
IMPORTANT

Follow this exact order. Each step depends on the previous one.

Step	Phase	Action	Estimated Time
1	Phase 1	Externalize secrets in all 4 repos	1 hour
2	Phase 1	Add .gitignore, .env.example, update README	30 min
3	Phase 2	Create GitHub repos, push code	30 min
4	Phase 3	Create Dockerfiles for all services	2 hours
5	Phase 3	Create frontend Nginx configs (SPA routing)	30 min
6	Phase 4	Update all DB URLs to point to unified mtdn database	30 min
7	Phase 5	Standardize JWT secret across all backends	30 min
8	Phase 6	Add Login page + portal section to main website	2 hours
9	Phase 7	Create master docker-compose.yml	1 hour
10	Phase 7	Test locally with docker compose up -d	1 hour
11	Phase 8	Purchase and setup VPS	1 hour
12	Phase 9	Configure Nginx reverse proxy	1 hour
13	Phase 11	Configure DNS records	15 min
14	Phase 9	Setup SSL with Let's Encrypt	30 min
15	Phase 10	Setup GitHub Actions CI/CD	1 hour
16	Phase 12	Final testing and verification	2 hours
Total Estimated Time: ~15 hours

Verification Plan
Automated Tests
bash

# 1. Test Docker builds
docker compose build --no-cache
# 2. Test all services start
docker compose up -d
docker compose ps  # All should show "Up"
# 3. Test health endpoints
curl -s http://localhost/api/health          # Website backend
curl -s http://localhost:8081/api/health     # Student backend
curl -s http://localhost:8082/api/health     # Admin backend
# 4. Test frontend serving
curl -s http://localhost | grep "<title>"    # Should return HTML
Manual Verification
Open http://mtdn.co.in — Main website loads with portal section
Click "Login" — Login page appears
Login as student → Redirects to student.mtdn.co.in/dashboard
Login as admin → Redirects to admin.mtdn.co.in/
Open trainer.mtdn.co.in → Trainer feedback form loads
Test SSL: All URLs work with https://
Push a code change → GitHub Actions auto-deploys
Security Verification
 No hardcoded passwords in git
 SSL working on all subdomains
 JWT tokens expire correctly
 CORS configured for production domains only
 Firewall only allows ports 22, 80, 443
