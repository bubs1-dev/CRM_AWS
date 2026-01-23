# 🚀 BizStack  
### Full-Stack CRM & ERP Platform

<p align="center">
  <img src="logo.png" alt="BizStack Logo" width="160"/>
</p>

<p align="center">
  <strong>BizStack</strong> is a modular, enterprise-style CRM & ERP web platform designed to manage customers, invoices, quotes, payments, and business metrics from a unified dashboard.
</p>

---

## 📌 Overview

BizStack is built to model **real-world business workflows**, focusing on scalability, clean architecture, and maintainability rather than being a simple CRUD demo.

The project follows a **hybrid Agile–Waterfall development approach**:
- **Waterfall** for core system planning and data modeling
- **Agile** for iterative feature development and UI refinement

---

## 🧠 How BizStack Works

1. Users authenticate using **JWT-based authentication**.
2. Each business entity (Customers, Invoices, Quotes, Payments) is handled via **REST APIs**.
3. The frontend communicates with the backend using standardized **CRUD workflows**.
4. Centralized state management ensures consistency across all modules.
5. A dashboard aggregates data to present **real-time business metrics**.

---

## 🏗️ System Architecture
<p>
 <img src="SystemArch.png" width="130">
 </p>


 
### Architectural Principles
- Modular design for easy feature expansion
- Clear separation of concerns
- Stateless authentication
- Reusable and consistent API patterns

---

## 🧩 Core Features

### CRM
- Customer creation and management
- Customer-linked invoices and quotes

### ERP
- Invoice lifecycle management
- Quote creation and conversion
- Payment and tax tracking

### Dashboard
- Invoice status overview
- Revenue summaries
- Customer activity insights

### Security
- JWT-based authentication
- Role-Based Access Control (RBAC)

---

## 🛠️ Tech Stack

### Frontend
- React
- Ant Design
- React Context API
- Vite

### Backend
- Node.js
- Express.js
- REST APIs

### Database
- MongoDB

### Authentication
- JWT
- RBAC

---

## 🔄 CRUD Workflow (Core Concept)

BizStack is built around **CRUD operations**, which form the foundation of most enterprise applications.

| Operation | Description |
|----------|------------|
| Create | Add customers, invoices, quotes |
| Read | Retrieve business data |
| Update | Modify invoice status or customer information |
| Delete | Archive or remove records |

This approach provides:
- Consistent API behavior
- Easier debugging and maintenance
- Scalable feature development

---

## 📂 Project Structure

<p>
 <img src="Crud.png" width="130">
 </p>



## ⚙️ Setup Instructions

### Prerequisites
- Node.js
- MongoDB
- npm or yarn

### Clone Repository
```bash
git clone https://github.com/your-username/bizstack.git
cd bizstack

Backend Setup

##cd backend
npm install
npm run dev

##Frontend Setup

cd frontend
npm install
npm run dev
