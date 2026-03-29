# Full Stack E-Commerce Application

## Project Overview
This is a complete full-stack e-commerce application built with:
- **Frontend**: React.js with Redux for state management
- **Backend**: Spring Boot with MySQL database
- **Communication**: REST APIs

## Project Structure

```
ecommerce-app/
├── frontend/                 # React Frontend Application
│   ├── src/
│   │   ├── components/      # Reusable React components
│   │   ├── pages/           # Page components
│   │   ├── redux/           # Redux state management
│   │   ├── services/        # API service calls
│   │   ├── styles/          # CSS and styling
│   │   ├── App.jsx          # Main App component
│   │   └── index.jsx        # Entry point
│   ├── public/              # Static files
│   ├── package.json         # Frontend dependencies
│   └── .env                 # Environment variables
│
├── backend/                 # Spring Boot Backend Application
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── com/ecommerce/
│   │   │   │       ├── controller/      # REST Controllers
│   │   │   │       ├── service/         # Business logic
│   │   │   │       ├── repository/      # Database access
│   │   │   │       ├── model/           # Entity classes
│   │   │   │       ├── dto/             # Data Transfer Objects
│   │   │   │       ├── config/          # Configurations
│   │   │   │       └── EcommerceApplication.java
│   │   │   └── resources/
│   │   │       ├── application.properties
│   │   │       └── schema.sql
│   │   └── test/
│   ├── pom.xml              # Maven dependencies
│   └── .env                 # Environment variables
│
├── docs/                    # Documentation
└── README.md               # This file
```

## Getting Started

### Frontend Setup
1. Navigate to frontend folder
2. Install dependencies: `npm install`
3. Start development server: `npm start`
4. Application runs on: `http://localhost:3000`

### Backend Setup
1. Navigate to backend folder
2. Configure database in `application.properties`
3. Run: `mvn spring-boot:run`
4. API runs on: `http://localhost:8080`

## Technology Stack

### Frontend
- React 18+
- Redux Toolkit
- Axios
- React Router
- Tailwind CSS

### Backend
- Spring Boot 3.x
- Spring Data JPA
- MySQL
- Hibernate
- JWT Authentication

## API Endpoints (Coming Soon)
- Products CRUD
- User Authentication
- Shopping Cart
- Orders Management
- Payment Integration

## Database Schema (Coming Soon)
- Users table
- Products table
- Orders table
- OrderItems table
- Cart table

---
Created: March 30, 2026
Last Updated: March 30, 2026
