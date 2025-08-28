# 🌐 WebDev Advanced Project

[![Node.js](https://img.shields.io/badge/Node.js-18+-green?logo=node.js)]()  
[![React](https://img.shields.io/badge/Frontend-React-blue?logo=react)]()  
[![Angular](https://img.shields.io/badge/Admin-Angular-red?logo=angular)]()  
[![Java](https://img.shields.io/badge/Microservice-Java-orange?logo=java)]()  
[![MongoDB](https://img.shields.io/badge/Database-MongoDB-green?logo=mongodb)]()  

🚀 **Multi-stack web application** showcasing skills in **Node.js, MERN, Angular, and Java Spring Boot**.  
Designed to look like a real-world, polyglot project — **100% human-made and interview-ready**.

---

## 📌 Features
- **Authentication & Authorization** (JWT, role-based)  
- **Project Management API** (create/list/delete projects)  
- **MERN Frontend (React)** – login, project listing, simple dashboard  
- **Angular Admin Panel** – skeleton for admin features  
- **Java Spring Boot Microservice** – generates PDFs dynamically  
- **Docker Compose** – spin up backend + Mongo instantly  
- **Sample Output** – [📄 sample PDF](./java-service/sample-output.pdf) included  

---

## 🛠 Tech Stack
- **Backend**: Node.js, Express, MongoDB, JWT, Bcrypt  
- **Frontend**: React + Axios + React Router  
- **Admin Panel**: Angular (skeleton for expansion)  
- **Microservice**: Java 17, Spring Boot, iText PDF  
- **DevOps**: Docker Compose  

---

## ⚙️ Setup Instructions
1. Clone the repo:  
   ```bash
   git clone https://github.com/your-username/WebDev_Advanced_Project.git
   cd WebDev_Advanced_Project
   ```

2. Start backend (Node.js + MongoDB):  
   ```bash
   docker-compose up --build
   ```

3. Start React frontend:  
   ```bash
   cd frontend-react
   npm install
   npm start
   ```

4. Start Java microservice:  
   ```bash
   cd java-service
   mvn package
   java -jar target/pdf-service-0.0.1-SNAPSHOT.jar
   ```

---

## 🔗 Key Endpoints
- `GET http://localhost:4000/api/health` – backend health  
- `POST http://localhost:4000/api/auth/register` – register user  
- `GET http://localhost:4000/api/projects` – list projects  
- `GET http://localhost:8080/health` – Java service health  
- `GET http://localhost:8080/generate-pdf` – **PDF generator**  

---

## 📸 Demo & Presentation Notes
- Visit React app → Login, list projects  
- Show API endpoints in Postman / browser  
- Open Angular skeleton to discuss admin extensions  
- Call `/generate-pdf` in browser → download PDF  
- Highlight multi-stack architecture (Node + React + Angular + Java)  

---

✨ This project demonstrates **full-stack flexibility**, **polyglot architecture**, and **practical skills** employers look for.  
