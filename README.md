# 🎯 Point Area Checker

> **Recommended Repository Name**: `point-area-checker` or `geometric-point-validator`

A modern web application for validating whether points fall within a specific geometric area. Built with Angular and Java, featuring user authentication, interactive canvas visualization, and real-time point checking.

![Angular](https://img.shields.io/badge/Angular-19.2.0-DD0031?logo=angular&logoColor=white)
![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=java&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-42.7.2-316192?logo=postgresql&logoColor=white)
![PrimeNG](https://img.shields.io/badge/PrimeNG-19.0.8-0078FF?logo=primeng&logoColor=white)

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Configuration](#configuration)
- [Usage](#usage)
- [API Endpoints](#api-endpoints)
- [Database Schema](#database-schema)
- [Development](#development)
- [Building for Production](#building-for-production)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

Point Area Checker is a full-stack web application that allows users to:
- **Register and authenticate** with secure JWT-based sessions
- **Input coordinates** (X, Y) and radius (R) values
- **Visualize the geometric area** on an interactive canvas
- **Check if points belong** to the defined area using mathematical algorithms
- **View results history** in a detailed table with execution metrics
- **Manage their data** with history clearing and account deletion

The application checks if a point (x, y) falls within a composite geometric shape defined by radius R, consisting of:
- A quarter circle (when R > 0) or inverted quarter circle (when R < 0)
- A square region
- A triangular region

## ✨ Features

- 🔐 **User Authentication**: Secure registration and login with JWT tokens
- 🎨 **Interactive Canvas**: Visual representation of the geometric area with click-to-check functionality
- 📊 **Results Table**: Comprehensive history of all checked points with timestamps and execution times
- 🎚️ **Dynamic Controls**: Sliders and input fields for precise coordinate selection
- 🔄 **Real-time Updates**: Instant visualization of point checking results
- 💾 **Data Persistence**: PostgreSQL database for storing user data and results
- 🧹 **History Management**: Clear point history and account deletion capabilities
- 📱 **Responsive Design**: Modern UI built with PrimeNG components

## 🏗️ Architecture

The application follows a **client-server architecture**:

```
┌─────────────────┐         HTTP/REST         ┌─────────────────┐
│                 │ ◄────────────────────────► │                 │
│  Angular Client │                            │  Java Backend   │
│   (Frontend)    │                            │   (JAX-RS API)  │
│                 │                            │                 │
└─────────────────┘                            └────────┬────────┘
                                                        │
                                                        │ JDBC
                                                        ▼
                                                ┌───────────────┐
                                                │  PostgreSQL   │
                                                │   Database    │
                                                └───────────────┘
```

### Frontend (`backend/` directory)
- **Framework**: Angular 19 with standalone components
- **UI Library**: PrimeNG 19
- **State Management**: NgRx Store
- **HTTP Client**: Axios
- **Routing**: Angular Router

### Backend (`frontend/` directory)
- **Framework**: Java 17 with Jakarta EE
- **API**: JAX-RS (RESTEasy)
- **ORM**: Hibernate 5.6
- **Database**: PostgreSQL
- **Authentication**: JWT (JSON Web Tokens)
- **Connection Pooling**: C3P0

## 🛠️ Technology Stack

### Frontend
- **Angular**: ^19.1.0
- **PrimeNG**: ^19.0.8
- **NgRx Store**: ^19.0.1
- **Axios**: ^1.8.1
- **TypeScript**: ~5.7.2

### Backend
- **Java**: 17
- **Jakarta EE**: 10.0.0
- **Hibernate**: 5.6.14.Final
- **PostgreSQL Driver**: 42.7.2
- **JWT (JJWT)**: 0.12.6
- **RESTEasy**: JAX-RS implementation
- **C3P0**: Connection pooling

## 📁 Project Structure

```
.
├── backend/                    # Angular Frontend Application
│   ├── src/
│   │   ├── app/
│   │   │   ├── auth/          # Authentication component
│   │   │   ├── main-page/     # Main application page
│   │   │   ├── store/         # NgRx state management
│   │   │   └── app.component.*
│   │   ├── index.html
│   │   └── main.ts
│   ├── angular.json
│   └── package.json
│
├── frontend/                   # Java Backend Application
│   ├── src/main/java/
│   │   └── org/web_4th_lab/web_4th_lab/
│   │       ├── Beans/         # Business logic services
│   │       ├── DAOServices/   # Data access layer
│   │       ├── entities/      # JPA entities
│   │       ├── Filters/       # CORS and SPA filters
│   │       ├── resources/     # REST controllers
│   │       ├── Utils/         # Utility classes
│   │       └── rest/          # REST application config
│   ├── pom.xml
│   └── src/main/webapp/
│
└── README.md
```

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js**: v18.x or higher
- **npm**: v9.x or higher (comes with Node.js)
- **Java JDK**: 17 or higher
- **Maven**: 3.8.x or higher
- **PostgreSQL**: 12.x or higher
- **Angular CLI**: 19.x (install globally: `npm install -g @angular/cli`)

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd <repository-name>
```

### 2. Database Setup

Create a PostgreSQL database:

```sql
CREATE DATABASE point_checker_db;
```

Update database connection settings in `frontend/src/main/resources/hibernate.cfg.xml` (or your configuration file):

```xml
<property name="hibernate.connection.url">jdbc:postgresql://localhost:5432/point_checker_db</property>
<property name="hibernate.connection.username">your_username</property>
<property name="hibernate.connection.password">your_password</property>
```

Hibernate will automatically create the required tables on first run.

### 3. Backend Setup

Navigate to the backend directory:

```bash
cd frontend
```

Build the project:

```bash
mvn clean install
```

Deploy the WAR file to your application server (e.g., Apache Tomcat, WildFly, or GlassFish).

**For development**, you can use an embedded server or configure your IDE to run the application.

### 4. Frontend Setup

Navigate to the frontend directory:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

### 5. Configuration

Update the API endpoint in `backend/src/app/auth/auth.component.ts` and `backend/src/app/main-page/main-page.component.ts` if your backend runs on a different port:

```typescript
// Change localhost:8080 to your backend URL
const response = await axios.get(`http://localhost:8080/web_4th_lab-1.0/rest/...`);
```

## 💻 Usage

### Starting the Application

1. **Start PostgreSQL** database server

2. **Start the Backend**:
   - Deploy the WAR file to your application server
   - The backend will be available at `http://localhost:8080/web_4th_lab-1.0/`

3. **Start the Frontend**:
   ```bash
   cd backend
   ng serve
   ```
   The application will be available at `http://localhost:4200/`

### Using the Application

1. **Register/Login**: 
   - Navigate to the home page
   - Register a new account or login with existing credentials
   - Upon successful authentication, you'll be redirected to the main page

2. **Check Points**:
   - Use the sliders to set X and R values
   - Enter Y value in the input field (must be between -5 and 3)
   - Click "Отправить точку" (Send Point) button
   - Or click directly on the canvas to check a point

3. **View Results**:
   - Checked points appear on the canvas (green for hits, red for misses)
   - View detailed results in the table below

4. **Manage Data**:
   - Click "Очистить историю" (Clear History) to remove all points
   - Click "Удалить Аккаунт" (Delete Account) to delete your account
   - Click "Покинуть Аккаунт" (Log Out) to sign out

## 🔌 API Endpoints

### Authentication

#### Register User
```
GET /web_4th_lab-1.0/rest/authorization/register
Query Parameters:
  - username: string
  - password: string
```

#### Authorize User
```
GET /web_4th_lab-1.0/rest/authorization/authorize
Query Parameters:
  - username: string
  - password: string
Response: "Authorized:userId%token"
```

### Point Checking

#### Check Point
```
GET /web_4th_lab-1.0/rest/pointChecker/checkPoint
Query Parameters:
  - x_cord: number
  - y_cord: number
  - radius: number
  - id: string (user ID)
  - token: string (JWT token)
```

#### Get Points History
```
GET /web_4th_lab-1.0/rest/pointChecker/getPoints
Query Parameters:
  - id: string (user ID)
  - token: string (JWT token)
```

#### Clear Points History
```
GET /web_4th_lab-1.0/rest/pointChecker/clearPointsHistory
Query Parameters:
  - id: string (user ID)
  - token: string (JWT token)
```

#### Delete User
```
GET /web_4th_lab-1.0/rest/pointChecker/deleteUser
Query Parameters:
  - id: string (user ID)
  - token: string (JWT token)
```

## 🗄️ Database Schema

### Users Table
```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL
);
```

### Results Table
```sql
CREATE TABLE results (
    id SERIAL PRIMARY KEY,
    x_cord DOUBLE PRECISION NOT NULL,
    y_cord DOUBLE PRECISION NOT NULL,
    radius DOUBLE PRECISION NOT NULL,
    result BOOLEAN NOT NULL,
    requesttime VARCHAR(255) NOT NULL,
    executiontime BIGINT NOT NULL,
    user_id INTEGER REFERENCES users(id)
);
```

## 🔧 Development

### Running Tests

**Frontend**:
```bash
cd backend
ng test
```

**Backend**:
```bash
cd frontend
mvn test
```

### Code Style

- **Frontend**: Follow Angular style guide and use TypeScript strict mode
- **Backend**: Follow Java naming conventions and Jakarta EE best practices

### Adding New Features

1. **Frontend**: Create components in `backend/src/app/`
2. **Backend**: Add REST endpoints in `frontend/src/main/java/.../resources/`
3. **Database**: Update entities in `frontend/src/main/java/.../entities/`

## 📦 Building for Production

### Frontend

```bash
cd backend
ng build --configuration production
```

Output will be in `backend/dist/`

### Backend

```bash
cd frontend
mvn clean package
```

WAR file will be in `frontend/target/web_4th_lab-1.0.war`

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is part of a university laboratory assignment. All rights reserved.

## 👨‍💻 Author

Developed as part of Web Development Lab #4 coursework.

---

**Note**: The folder naming (`backend/` for frontend and `frontend/` for backend) is a legacy convention from the original project structure. Consider refactoring for clarity in future versions.
