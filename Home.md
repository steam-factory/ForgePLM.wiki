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

```text
Customer → Project → ECO → Part → Revision → Artifact