# 🛡️ SupplyChain-ERP-Frontend-Angular

<div align="center">
  <img src="https://img.shields.io/badge/Angular_21-DD0031?style=for-the-badge&logo=angular&logoColor=white" alt="Angular" />
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Bootstrap_5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap" />
  <img src="https://img.shields.io/badge/RxJS-B7178C?style=for-the-badge&logo=reactivex&logoColor=white" alt="RxJS" />
</div>

---

## 📖 Project Overview
This repository contains the **Angular Frontend Application** for an enterprise-level Supply Chain and ERP system. Built with the latest **Angular 21** and **Standalone Components**, this project heavily focuses on **Admin Operations, Security, and Master Data Management (MDM)**. It provides a highly interactive and secure command center to configure the entire ecosystem of the ERP, ensuring seamless data flow to the interconnected backend services.

---

## 🚀 Core Modules & Features

- **🔐 Role-Based Access Control (RBAC):** Comprehensive role management interface. Administrators can dynamically create roles and map permissions to restrict unauthorized access across the application utilizing Angular Route Guards (`CanActivate`).
- **⚙️ Master Data Management (MDM):** Extensive CRUD interfaces for system-wide entities. Features robust management for Departments, Currencies, Unit Sets, and advanced Multi-step Product configurations.
- **📊 Interactive Dashboard & Analytics:** Real-time data visualization providing key metrics, pending operations, and overall system health status at a glance.
- **📑 Dynamic Reporting System:** Configurable reporting interfaces allowing management to generate, filter, and export critical business data.
- **🔄 State Management & Reactive Forms:** Heavy utilization of **RxJS** for asynchronous data handling and **Angular Reactive Forms** with custom validators for complex data entry (e.g., Product Add Form).
- **🎨 Responsive UI/UX:** Clean, corporate layouts built with **Bootstrap 5**, ensuring consistency across tables, modals, and dynamic components.

---

## 📸 UI Showcases (Admin & Configuration)
*Click on the dropdowns below to expand the application screenshots:*

<details>
  <summary><b>📊 1. Admin Dashboard & Analytics</b></summary>
  <br/>
  <img src="Dashboard-Ang.png" alt="Admin Dashboard" />
</details>

<details>
  <summary><b>🛡️ 2. Security & Role Management</b></summary>
  <br/>
  <img src="Role-Management.png" alt="Role Management" />
</details>

<details>
  <summary><b>⚙️ 3. Master Data: Departments & Currencies</b></summary>
  <br/>
  <img src="Department.png" alt="Department Management" />
  <br/><br/>
  <img src="Currencies.png" alt="Currency Management" />
</details>

<details>
  <summary><b>📦 4. Product Configuration Form</b></summary>
  <br/>
  <img src="ProductAdd.png" alt="Add Product Form" />
</details>

<details>
  <summary><b>📑 5. System Reports</b></summary>
  <br/>
  <img src="Reports.png" alt="Reports Interface" />
</details>

---

## 📂 Project Architecture

The application follows a highly modular directory structure utilizing lazy loading and core singletons:

```text
📁 src/app
 ├── 📁 core          # Singleton services, Auth Interceptors, Route Guards
 ├── 📁 layout        # Master layouts (Sidebar, Header, Protected Admin Area)
 ├── 📁 modules       # Feature modules (Lazy Loaded)
 │   ├── 📁 admin     # Role Management, Users, Security
 │   ├── 📁 dashboard # Admin metrics and charts
 │   ├── 📁 master    # MDM (Departments, Currencies, Products)
 │   └── 📁 reports   # System-wide reporting tools
 ├── 📁 shared        # Reusable components, custom pipes, and directives
 ├── 📄 app.routes.ts # Centralized routing configuration
 └── 📄 app.config.ts # Application-wide providers and configurations
