
---

## 📄 `docs/architecture.md`

```md
# 🧱 TaskFlow Architecture

## Overview

TaskFlow is designed with separation of concerns and modern best practices:

- **Frontend**: React + TypeScript SPA, powered by Redux Toolkit & React Query
- **Backend**: Node.js + Express REST API with PostgreSQL for persistence
- **Real-time**: Socket.IO for task updates & team collaboration
- **Auth**: Secure JWT authentication with role-based access control (RBAC)
- **Deployment**: Dockerized services and PostgreSQL container

---

## Modules

### 1. Authentication
- Register, Login, Logout
- JWT token management
- Role-based access

### 2. Project Management
- Create, update, delete projects
- Add members to projects

### 3. Task Management
- Assign tasks to users
- Change status: `To Do`, `In Progress`, `Done`
- Commenting system

### 4. Real-Time Updates
- Task changes broadcast using Socket.IO
- Live notifications and updates

---

## Entity Diagram (Simplified)

```txt
User
 ├── id
 ├── name
 ├── email
 ├── password (hashed)
 └── role: ['admin', 'member']

Project
 ├── id
 ├── name
 ├── description
 └── owner_id → User.id

Task
 ├── id
 ├── title
 ├── status
 ├── project_id → Project.id
 └── assigned_to → User.id
