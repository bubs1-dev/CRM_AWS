📦 BizStack
Full-Stack CRM & ERP Platform
<p align="center"> <img src="assets/bizstack-logo.png" alt="BizStack Logo" width="160"/> </p> <p align="center"> <strong>BizStack</strong> is a modular, enterprise-style CRM & ERP web platform designed to manage customers, invoices, quotes, payments, and business metrics from a single dashboard. </p>
🚀 Overview

BizStack is built to simulate real-world business workflows rather than being a simple CRUD demo.
It focuses on clean architecture, scalability, and maintainability, following patterns commonly used in production ERP systems.

The project uses a hybrid Agile–Waterfall development approach:

Waterfall for core system design

Agile for feature iteration and UI refinement

🧠 How BizStack Works (High-Level)

Users authenticate using JWT-based authentication.

Each business entity (Customers, Invoices, Quotes, Payments) is managed via REST APIs.

The frontend communicates with the backend using standardized CRUD workflows.

Centralized state management ensures consistency across modules.

A dashboard aggregates data and presents real-time business metrics.

🏗️ System Architecture
Frontend (React + Ant Design)
        |
        | REST APIs
        |
Backend (Node.js + Express)
        |
        |
Database (MongoDB)

Key Architectural Principles

Modular design (easy to add new ERP modules)

Clear separation of concerns

Stateless authentication

Reusable CRUD patterns

🧩 Core Features
✅ CRM

Customer creation and management

Customer-linked invoices and quotes

✅ ERP

Invoice lifecycle management

Quote generation and conversion

Payment and tax tracking

✅ Dashboard

Invoice status overview

Revenue summaries

Customer activity insights

✅ Security

JWT-based authentication

Role-Based Access Control (RBAC)

🛠️ Tech Stack
Frontend

React

Ant Design

React Context API

Vite

Backend

Node.js

Express.js

REST APIs

Database

MongoDB

Authentication

JWT

RBAC

🔄 CRUD Workflow (Core Concept)

BizStack is built around CRUD operations, which form the foundation of all ERP systems.

Operation	Purpose
Create	Add customers, invoices, quotes
Read	Fetch business data
Update	Modify invoice status, customer info
Delete	Archive or remove records

This standardized approach ensures:

Consistent API behavior

Easier debugging

Scalable feature expansion

📂 Project Structure (Simplified)
bizstack/
├── frontend/
│   ├── components/
│   ├── layouts/
│   ├── pages/
│   └── context/
├── backend/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   └── middleware/
└── README.md

⚙️ Setup Instructions
Prerequisites

Node.js

MongoDB

npm / yarn

Clone Repository
git clone https://github.com/your-username/bizstack.git
cd bizstack

Backend Setup
cd backend
npm install
npm run dev

Frontend Setup
cd frontend
npm install
npm run dev

🧪 Future Enhancements

Multi-tenant support

Inventory management

Analytics & reporting module

Role-based dashboards

Cloud deployment automation

🧑‍💻 Author

Pushpraj Singh
B.Tech (ECE), NIT Hamirpur
GitHub: https://github.com/bubsl-dev

LinkedIn: https://linkedin.com/in/pushpraj-singh

📌 Why BizStack?

BizStack was built to:

Understand enterprise software architecture

Practice real-world backend & frontend integration

Learn how CRM/ERP systems work internally

Build something scalable, not just functional

⭐ If you like this project

Star the repository and feel free to explore or extend it.