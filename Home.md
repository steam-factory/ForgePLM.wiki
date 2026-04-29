# ForgePLM

ForgePLM is a lightweight, engineering-focused PLM layer designed to bring structure, discipline, and clarity to SolidWorks-based workflows — without replacing PDM.

---

## 🎯 What is ForgePLM?

ForgePLM sits **above** file-based version control systems (like SolidWorks PDM) and manages:

- Engineering intent
- ECO-driven workflows
- Part and revision structure
- Controlled production outputs (artifacts)

It does **not** attempt to manage file versions or replace PDM.

---

## 🧠 Core Philosophy

ForgePLM is built around one foundational principle:

> **Engineering data and production data must never be confused.**

### 🔒 Rules

- ❌ Engineering files are **not** used for production  
- ❌ Production outputs are **not** used for engineering  
- ✅ All production data must be derived from a **controlled engineering record**  
- ✅ Every artifact must be tied to a **specific ECO and revision**

---

## 🧱 System Model

ForgePLM organizes engineering data into a strict, traceable hierarchy:

Customer → Project → ECO → Part → Revision → Artifact

### Key Concepts

- **Customer**  
  Organization or client

- **Project**  
  A scoped body of work tied to a customer

- **ECO (Engineering Change Order)**  
  The central control mechanism for all engineering changes

- **Part**  
  A uniquely identified component or assembly

- **Revision**  
  A specific version of a part, always tied to an ECO

- **Artifact** *(in development)*  
  A controlled, production-ready output (STEP, PDF, STL, etc.)

---

## ⚙️ Architecture Overview

ForgePLM consists of three primary components:

### 🖥️ Administrator Dashboard
- Manage customers, projects, ECOs, and parts
- Provides a structured UI for engineering control

### ⚙️ Runtime API
- Handles business logic and database interaction
- Enforces system rules and data integrity

### 🔧 SolidWorks Add-In
- Integrates directly into SolidWorks
- Applies ForgePLM metadata to active models
- Bridges CAD with structured engineering control

---

## 🔌 Integration Philosophy

ForgePLM is designed to work **with** existing tools:

PDM → file/version control  
ForgePLM → engineering control

This separation allows:

- Reliable file management via PDM
- Structured engineering discipline via ForgePLM
- Clean integration with downstream systems

---

## 🚧 Current Status

ForgePLM is in an early but functional state:

- ✅ Customer → Project → ECO workflow
- ✅ Runtime API + Admin UI connected
- ✅ SolidWorks Add-In integration
- 🚧 Artifact generation (in progress)

---

## 🚀 Why ForgePLM?

Many teams struggle with:

- File naming chaos
- Unclear revision control
- Manual ECO processes
- Disconnect between CAD and production outputs

ForgePLM addresses these issues by enforcing:

- Clear structure
- Strong traceability
- Strict separation of concerns
- Lightweight, developer-friendly architecture

---

## 📚 Next Steps

- Explore the Core Concepts page to understand the system model in detail
- Review the Architecture page for technical structure
- Check the Roadmap for upcoming features

---

## 💬 Get Involved

Have ideas or feature requests?

👉 Head over to Discussions in the repository and join the conversation.

---

Welcome to ForgePLM 🔥

---

© 2026 Steam Factory LLC. Licensed under the MIT License.
