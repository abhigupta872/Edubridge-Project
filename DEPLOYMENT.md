# EDUBRIDGE Platform Deployment Guide

This document provides step-by-step instructions for deploying the **EDUBRIDGE** Full-Stack System into production.

---

## 🏗️ Architecture Overview

- **Frontend Client**: ReactJS + Vite deployed on **Vercel**.
- **Backend Service**: Spring Boot 3 (Java 21) REST API containerized with Docker on **Render** or **Railway**.
- **Database**: Cloud **MySQL 8.x** (Railway / Aiven / Managed MySQL).

---

## 1. 🗄️ Database Setup (Cloud MySQL)

1. Provision a Cloud MySQL Instance (e.g., on Railway, Aiven, or Render).
2. Obtain connection details:
   - Host / Domain
   - Port (Default: `3306`)
   - Database Name (`edubridge`)
   - Username (`root` or cloud user)
   - Password
3. Import initial seed data schema:
   ```bash
   mysql -h <MYSQL_HOST> -P <MYSQL_PORT> -u <MYSQL_USER> -p <DATABASE_NAME> < edubridge.sql
   ```

---

## 2. ☕ Backend Service Deployment (Render / Railway)

### Option A: Deploy via Dockerfile (Recommended)
1. Link your GitHub repository (`abhigupta872/Edubridge-Project`) to Render or Railway.
2. Set **Root Directory** to `backend`.
3. Set **Build System** to `Dockerfile` (using [backend/Dockerfile](file:///e:/EDUBRIDGE%20P/backend/Dockerfile)).
4. Configure Environment Variables:

| Variable Name | Example / Value | Description |
| :--- | :--- | :--- |
| `PORT` | `8086` | Server HTTP listening port |
| `SPRING_DATASOURCE_URL` | `jdbc:mysql://<MYSQL_HOST>:<MYSQL_PORT>/edubridge?createDatabaseIfNotExist=true&useSSL=false` | JDBC Connection URL |
| `SPRING_DATASOURCE_USERNAME` | `root` | Database username |
| `SPRING_DATASOURCE_PASSWORD` | `<your-db-password>` | Database password |
| `SPRING_JPA_HIBERNATE_DDL_AUTO` | `update` | DDL schema management mode |
| `JWT_SECRET` | `EduBridgeSecretKeyJwtTokenSecureHashKey2026` | 256-bit secret key for JWT validation |
| `JWT_EXPIRATION_MS` | `86400000` | Token expiration time (ms) |

5. Deploy the Web Service and copy your public backend URL (e.g. `https://edubridge-backend.onrender.com`).

---

## 3. ⚛️ Frontend Deployment (Vercel)

1. Log into **Vercel** and select **Import Project**.
2. Select your GitHub repository (`abhigupta872/Edubridge-Project`).
3. Set **Root Directory** to `frontend`.
4. Framework Preset: **Vite**.
5. Configure Environment Variables:

| Variable Name | Value | Description |
| :--- | :--- | :--- |
| `VITE_API_BASE_URL` | `https://<YOUR_BACKEND_DOMAIN>/api` | Public endpoint for backend REST API |

6. Deploy. Vercel will build using `npm run build` and route requests using [frontend/vercel.json](file:///e:/EDUBRIDGE%20P/frontend/vercel.json).

---

## 🔒 Security & CORS Validation

- Backend `SecurityConfig` allows origins matching `https://*.vercel.app` and `http://localhost:*`.
- Ensure `VITE_API_BASE_URL` ends with `/api` so that all REST requests map correctly to context path `/api`.
