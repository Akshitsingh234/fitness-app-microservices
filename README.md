# 🏋️ AI-Powered Fitness Application with Spring Boot, AI and Microservices

A full-stack fitness application developed using **Java, Spring Boot, Microservices, React, and AI integration**. This project focuses on building a scalable fitness platform where users can manage their activities and receive AI-powered fitness insights and recommendations.

## 🚀 Project Overview

This application follows a microservices architecture, with separate services responsible for user management, fitness activity tracking, and AI-based activity analysis.

## 🛠️ Tech Stack

- **Backend:** Java, Spring Boot, Spring Cloud
- **Frontend:** React.js
- **Databases:** PostgreSQL, MongoDB
- **Service Discovery:** Netflix Eureka
- **API Gateway:** Spring Cloud Gateway
- **Configuration Management:** Spring Cloud Config Server
- **Message Broker:** RabbitMQ
- **Communication:** REST APIs, Asynchronous Messaging
- **AI Integration:** AI-powered activity analysis and recommendations
- **Build Tool:** Maven

## 🧱 Microservices Architecture

The application consists of the following microservices:

| Service | Description |
|---|---|
| User Service | Handles user registration and user-related information |
| Activity Service | Manages and stores users' fitness activities |
| AI Service | Analyzes fitness activities and generates AI-powered recommendations |
| API Gateway | Acts as a single entry point for client requests |
| Eureka Server | Handles service registration and discovery |
| Config Server | Provides centralized configuration management |

## ✨ Key Features

- User registration and management.
- Fitness activity tracking and management.
- AI-powered fitness activity analysis.
- Personalized fitness recommendations.
- Microservices-based backend architecture.
- Service discovery using Netflix Eureka.
- Centralized configuration using Spring Cloud Config.
- API routing using Spring Cloud Gateway.
- Asynchronous communication using RabbitMQ.
- Integration of PostgreSQL and MongoDB.
- React-based frontend.

## 🔄 Application Workflow

1. Users interact with the application through the React frontend.
2. API Gateway routes incoming requests to the appropriate microservice.
3. User Service manages user-related operations.
4. Activity Service handles fitness activity data.
5. RabbitMQ enables asynchronous communication between services.
6. AI Service processes activity information and generates AI-based insights.
7. Users receive personalized fitness recommendations.

## ⚙️ How to Run the Project

### Prerequisites

- Java JDK
- Maven
- Node.js and npm
- PostgreSQL
- MongoDB
- RabbitMQ

### Backend Setup

1. Clone the repository:

   ```bash
   git clone <your-repository-url>
   ```

2. Open the project in IntelliJ IDEA.

3. Configure the required database and service properties in the respective `application.properties` files.

4. Start the services in the following order:

   - Config Server
   - Eureka Server
   - User Service
   - Activity Service
   - AI Service
   - API Gateway

### Frontend Setup

1. Navigate to the frontend directory.
2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the frontend:

   ```bash
   npm run dev
   ```

## 📚 Key Learnings

- Building microservices using Spring Boot and Spring Cloud.
- Implementing service discovery with Netflix Eureka.
- Managing configurations using Spring Cloud Config.
- Implementing API Gateway for request routing.
- Understanding asynchronous communication with RabbitMQ.
- Working with relational and NoSQL databases.
- Integrating AI capabilities into Spring Boot applications.
- Connecting React frontend with Spring Boot backend services.

## 👨‍💻 Author

**Akshit Singh**

Java Developer | Spring Boot | Microservices | React.js | AI Integration
