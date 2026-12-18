# 🛒 EasyKart – Full Stack E-Commerce Application

## 📌 Project Overview

EasyKart is a full-stack E-Commerce application developed using Java Spring Boot and React.js. It is designed to provide an online shopping experience with a modular backend architecture.

The project uses Spring Boot for backend development, React.js for the frontend, MySQL for database management, Spring Cloud Gateway for API routing, and Netflix Eureka for service discovery.

## 🚀 Technology Stack

### Backend
- Java
- Spring Boot
- Spring MVC
- Spring Data JPA
- Hibernate
- Spring Cloud Gateway
- Netflix Eureka Server
- RESTful APIs
- Maven

### Frontend
- React.js
- JavaScript
- HTML5
- CSS3

### Database
- MySQL

### Development Tools
- IntelliJ IDEA
- Visual Studio Code
- Postman
- Git and GitHub
- Maven
- npm

## 🏗️ System Architecture

EasyKart follows a modular client-server architecture.

```text
             React.js Frontend
                     |
                     |
                 API Gateway
                     |
                     |
              Eureka Server
              (Service Discovery)
                     |
                     |
             Spring Boot Backend
                     |
                     |
                  MySQL
```

## ✨ Key Features

The application is designed to support:

- User Registration and Login
- Product Management
- Product Listing
- Product Search
- Product Details
- Shopping Cart Management
- Order Management
- REST API Integration

*Note: Update this list to include only features implemented in the current version.*

## 📂 Project Structure

```text
easykart-fullstack/
│
├── ApiGateway/
│   └── Spring Boot API Gateway
│
├── EasyKartBackend/
│   └── Spring Boot Backend Application
│
├── EurekaServer/
│   └── Eureka Service Discovery Server
│
├── easykart-frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── App.js
│   │
│   ├── package.json
│   └── ...
│
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

Install the following:

- JDK 21
- Maven
- Node.js and npm
- MySQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/manojHasareddy/easykart-fullstack.git

cd easykart-fullstack
```

### 2. Configure the Database

Create the MySQL database required by your backend.

```sql
CREATE DATABASE easykart;
```

Configure the database URL, username, and password in the appropriate Spring Boot application configuration.

Do not upload database passwords or API secrets to GitHub.

### 3. Start Eureka Server

Open the EurekaServer project in IntelliJ IDEA and run its Spring Boot application.

### 4. Start API Gateway

Open the ApiGateway project and run its Spring Boot application.

### 5. Start Backend

Open EasyKartBackend and run its Spring Boot application.

Ensure the backend services are registered with Eureka if your implementation uses service discovery.

### 6. Start React Frontend

Open a terminal:

```bash
cd easykart-frontend

npm install

npm run dev
```

Open the local URL displayed by Vite in your browser.

*Note: Configure application ports, service URLs, database settings, and startup order according to your actual project configuration.*

## 🔌 API Documentation

The frontend communicates with the backend through RESTful APIs.

API requests are routed through the API Gateway where configured.

Add your actual API endpoints and Postman collection here.

## 🔐 Security

Security features should be documented according to the current implementation, such as:

- User authentication
- Password encryption
- JWT authentication
- Role-based access control

## 🎯 Learning Outcomes

- Developed a full-stack application using Java and React.js.
- Practiced microservices architecture concepts.
- Implemented RESTful API communication.
- Worked with Spring Cloud Gateway and Eureka Service Discovery.
- Integrated backend applications with MySQL.
- Gained practical experience with Git and GitHub.

## 👨‍💻 Author

**Manoj Siddappa Hasareddy**

Software Engineer | Java Backend Developer

- GitHub: https://github.com/manojHasareddy

## ⭐ Support

If you find this project useful, feel free to explore the repository and provide feedback.
