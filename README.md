# 🧱 Steel Production Management System

## 📌 Overview

This project is a modular **Steel Production Management System** designed for managing and evolving production processes in a steel manufacturing environment.

The system is being developed as a scalable full-stack platform that will grow over time from a recipe-based system into a full production planning and calculation system.

---

## 🧠 System Vision

The goal of this platform is to replace and modernize a legacy steel production system by introducing:

- Modular architecture
- Scalable backend design
- Flexible production data model
- Extensible calculation logic

---

## 🧠 Tech Stack

- Java 17 / Spring Boot
- PostgreSQL
- React
- REST API
- Docker / Docker Compose

---

## 📦 Current Scope (MVP)

At the current stage, the system includes:

- Steel grades management
- Steel recipes management
- Basic production data handling

---

## 🔮 Planned Extensions

The system is designed to grow into a full production management platform, including:

- Product catalog / reference data system
- Production specification calculations
- Material norms and coefficients
- Reporting module
- Role-based authentication (JWT)
- Advanced analytics and production optimization

---

## 🏗 Architecture

The system follows a modular full-stack architecture:

- **Frontend** → React-based UI (separate repository)
- **Backend** → Spring Boot REST API (separate repository)
- **Database** → PostgreSQL (shared data layer)
- **Platform Layer** → Orchestration via Docker (future)

---

## 🔗 Repositories

### Core modules

- 🎨 Frontend: https://github.com/OlgaStarikova/steel-frontend  
- ⚙️ Backend: https://github.com/OlgaStarikova/steel-backend

---

## 🚀 How to run (future)

Once Docker setup is completed:

```bash id="docker_future"
git clone https://github.com/YOUR_USERNAME/steel-system-platform
cd steel-system-platform
docker-compose up --build
