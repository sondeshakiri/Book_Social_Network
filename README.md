# 📚 Book Social Network

A full-stack web application that allows users to manage their book collections and connect with a community of book enthusiasts. Built with **Spring Boot** and **Angular**, the application supports secure user authentication using **JWT tokens** and is fully containerized using **Docker**.

---

## 🚀 Overview

**Book Social Network** is a full-featured book sharing and management platform, offering:

- User registration and email verification
- Secure login and session management with JWT
- Book creation, editing, sharing, archiving
- Book borrowing and availability checks
- Book return process and approval by the book owner

🔧 This project follows a **monorepo structure**, meaning both the **frontend (Angular)** and **backend (Spring Boot)** are contained within a single unified repository. This simplifies development, versioning, and Docker-based deployment.

---

## ✨ Features

### 🔐 User & Authentication
- **User Registration**: Create a new account
- **Email Validation**: Activate accounts via secure validation links
- **Login**: Authenticate using email and password
- **JWT-based Security**: Stateless session management using JSON Web Tokens

### 📖 Book Management
- **Create / Update / Archive**: Manage personal book collection
- **Share Books**: Make books available to other users
- **Borrowing System**: Borrow books if available
- **Return System**: Return borrowed books with owner approval

---

## 🧰 Technologies Used

### Backend (`book-network`)
- **Spring Boot 3**
- **Spring Security 6**
- **JWT Token Authentication**
- **Spring Data JPA**
- **JSR-303 + Spring Validation**
- **OpenAPI + Swagger UI**
- **Docker**
- **GitHub Actions** *(CI/CD pipelines)*

### Frontend (`book-network-ui`)
- **Angular**
- **Component-Based Architecture**
- **Lazy Loading Modules**
- **Authentication Guard**
- **OpenAPI Generator (Angular client)**
- **Bootstrap 5**

---

## 🐳 Running with Docker

The application is fully containerized using Docker. Make sure Docker is installed and running on your system.

### 🛠 Requirements
- Docker
- Docker Compose


