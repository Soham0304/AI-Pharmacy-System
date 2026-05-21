# AI Pharmacy System

An intelligent pharmacy management system built using:

* Java Spring Boot (Backend)
* React + Vite (Frontend)
* FastAPI + LangChain + Groq (AI Services)
* MySQL Database

This project provides medicine management, AI-powered pharmacy assistance, refill alerts, and medicine ordering features.

---

# Features

## Pharmacy Management

* Medicine inventory management
* Stock checking
* Customer refill alerts
* Order placement system
* Customer management

## AI Assistant (PharmBot)

* AI-powered pharmacy chatbot
* Medicine availability checking
* Refill reminder assistance
* Medicine ordering support
* Tool-calling agent using LangChain

## Tech Stack

### Frontend

* React
* Vite
* Tailwind CSS
* Axios

### Backend

* Java Spring Boot
* Maven
* REST APIs
* MySQL

### AI Services

* FastAPI
* LangChain
* Groq LLM
* Python

---

# Project Structure

```text
AI Pharmacy System/
│
├── frontend/          # React frontend
├── backend/           # Spring Boot backend
├── ai_services/       # FastAPI AI services
├── .gitignore
└── README.md
```

---

# Installation & Setup

## 1. Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-Pharmacy-System.git
cd "AI Pharmacy System"
```

---

# Frontend Setup

Go to frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Run frontend:

```bash
npm run dev
```

Frontend runs on:

```text
http://localhost:5173
```

---

# Backend Setup

Go to backend directory:

```bash
cd backend
```

Run Spring Boot application:

```powershell
.\mvnw.cmd spring-boot:run
```

Backend runs on:

```text
http://localhost:8080
```

---

# AI Service Setup

Go to AI services directory:

```bash
cd ai_services
```

Create virtual environment:

```bash
python -m venv venv
```

Activate virtual environment:

### PowerShell

```powershell
.\venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
```

Run FastAPI server:

```bash
uvicorn app.main:app --reload --port 8000
```

AI service runs on:

```text
http://localhost:8000
```



---

# API Integrations

## Groq API

Used for:

* AI chatbot responses
* LangChain agent execution
* Pharmacy assistant automation



---




