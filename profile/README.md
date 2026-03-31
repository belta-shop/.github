# Beltashop | Full Stack E-Commerce Platform

<p align="center">
  <img src="./preview.jpeg" alt="Project Preview" style="width: 100%; height: auto;" />
</p>

## 📌 Summary
A scalable full-stack e-commerce platform designed with multi-role support, secure authentication, and high performance. The system includes JWT-based authentication combined with OTP verification, multi-language support, background job processing, and a set of well-structured RESTful APIs.

---

## 🌐 Live Preview

- **Store Website:** https://shop.imbeltagy.com  
- **Admin Panel:** https://admin-shop.imbeltagy.com  

---

## 📦 Repositories

- **API:** https://github.com/belta-shop/backend  
- **Store Website:** https://github.com/belta-shop/store  
- **Admin Panel:** https://github.com/belta-shop/admin-control-panel  

---

## 🚀 Deployment

- **Deployed on:** Custom VPS (Virtual Private Server)

---

## ⚙️ Features

- 🔐 **Authentication & Authorization**
  - JWT-based authentication
  - OTP verification for enhanced security
  - Role-based access control (Admin, User)

- 🌍 **Multi-language Support**
  - Internationalization ready for scalable global usage

- 🛒 **E-Commerce Core**
  - Product management
  - Order processing
  - User management
  - Admin dashboard

- ⚡ **Performance & Scalability**
  - Redis caching for fast data access
  - Optimized API structure
  - Scalable architecture

- 🧠 **Background Jobs**
  - Queue system using BullMQ
  - Asynchronous task processing
  - Reliable job retries and scheduling

- 📧 **Email System**
  - Email sending via Nodemailer
  - Transactional emails (e.g., OTP, notifications, order updates)

- 🔌 **External Integrations**
  - Stripe payment gateway
  - Azure Blob Storage for file uploads

---

## 🧰 Tech Stack

### Frontend
- Next.js
- TypeScript
- Tailwind CSS
- Material-UI

### Backend
- Node.js
- Express.js
- MongoDB
- Redis
- BullMQ (background job processing)
- Nodemailer (email service)

### Integrations
- Stripe API
- Azure Storage API

---

## 🏗️ Architecture Overview

- RESTful API design
- Separation of concerns between frontend and backend
- Queue-based background processing for heavy or async tasks
- Modular and scalable backend services
- Secure environment-based configuration
- Token-based session handling

---

## 🚀 Highlights

- Clean and maintainable codebase
- Production-ready structure
- Designed for scalability and extensibility
- Supports multiple user roles and permissions
- Background job system to offload heavy tasks
- Integrated third-party services for payments, storage, and emails

---

## 📂 Project Status

✔️ Completed (Core features implemented)  
🔄 Continuously maintainable and extendable  

---

## 📌 Notes

- Environment variables are required for API keys (Stripe, Azure, JWT secrets, SMTP config).
- Redis is used both for caching and as a broker for BullMQ queues.
- BullMQ handles retries, delayed jobs, and failure recovery for critical workflows like email delivery.
- The system is designed with modularity to allow future microservices migration if needed.

---