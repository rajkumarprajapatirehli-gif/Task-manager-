# FastAPI Task Management API 🚀

A Task Management REST API built using **Python, FastAPI, PostgreSQL, SQLAlchemy, JWT Authentication, Redis, and Docker**.

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-0.111-009688?logo=fastapi)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM-red)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker)
![Pytest](https://img.shields.io/badge/Testing-Pytest-green)

---

## 📋 Project Overview

The **FastAPI Task Management API** is a backend application designed to manage user tasks through RESTful APIs.

It provides secure user authentication, task creation and management, filtering, pagination, and database integration.

Users can register, log in, and manage their tasks using authenticated API endpoints.

This project demonstrates practical backend development concepts using modern Python technologies.

## ✨ Key Features

| Feature | Description |
|---|---|
| 🔐 JWT Authentication | Secure user registration and login |
| 👤 User Management | User account creation and authentication |
| 📝 Task CRUD | Create, read, update, and delete tasks |
| 🔍 Filtering | Filter tasks by status and priority |
| 🔎 Search | Search tasks using keywords |
| 📄 Pagination | Retrieve tasks in manageable pages |
| 🐘 PostgreSQL | Relational database integration |
| ⚡ Async SQLAlchemy | Asynchronous database operations |
| 🛡️ Rate Limiting | Redis-based API rate limiting |
| 🐳 Docker | Containerized application setup |
| 🧪 Testing | Pytest test suite with async support |
| 📚 API Documentation | Automatic Swagger UI and ReDoc |

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| FastAPI | REST API development |
| SQLAlchemy | ORM and database operations |
| PostgreSQL | Database management |
| Redis | Caching and rate limiting |
| Pydantic | Request validation and data schemas |
| JWT | Authentication and authorization |
| Docker | Application containerization |
| Pytest | Application testing |
| Uvicorn | ASGI server |

## 🏗️ Project Architecture

The application follows a layered backend architecture.

1. **API Layer:** Handles incoming HTTP requests and API endpoints.
2. **Core Layer:** Manages configuration, security, and database connections.
3. **Models Layer:** Defines database models such as User and Task.
4. **Schemas Layer:** Handles request validation and response structures.
5. **Services Layer:** Contains application business logic.

## 🔐 Authentication Workflow

1. User registers using the registration endpoint.
2. User logs in with valid credentials.
3. API generates a JWT access token.
4. Client sends the token with protected API requests.
5. API verifies the token before allowing access to protected resources.

## 📖 API Endpoints

### Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/auth/register` | Register a new user |
| POST | `/api/v1/auth/login` | Login and receive JWT token |

### Task APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/tasks` | Get all tasks |
| POST | `/api/v1/tasks` | Create a new task |
| GET | `/api/v1/tasks/{id}` | Get task details |
| PUT | `/api/v1/tasks/{id}` | Update a task |
| DELETE | `/api/v1/tasks/{id}` | Delete a task |

**Note:** Protected task endpoints require a valid JWT access token.

## 🚀 Getting Started

### 1. Clone the Repository

Replace `YOUR_USERNAME/YOUR_REPOSITORY` with your actual GitHub repository path.

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git

cd YOUR_REPOSITORY
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root and configure the required database connection, JWT secret, and Redis settings.

Example:

```env
DATABASE_URL=postgresql+asyncpg://username:password@localhost:5432/taskdb

SECRET_KEY=your_secret_key
ALGORITHM=HS256

REDIS_URL=redis://localhost:6379
```

Use your actual database credentials and a secure secret key. Match the variable names with your application configuration.

### 5. Run the Application

```bash
uvicorn app.main:app --reload
```

The API will run at:

`http://localhost:8000`

### 6. Explore API Documentation

- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## 🐳 Docker Deployment

Build and start the application:

```bash
docker-compose up --build
```

Run services in the background:

```bash
docker-compose up -d
```

View application logs:

```bash
docker-compose logs -f api
```

Stop services:

```bash
docker-compose down
```

## 🧪 Testing

Run the test suite:

```bash
pytest
```

Run tests with coverage:

```bash
pytest --cov=app --cov-report=html
```

Run authentication tests:

```bash
pytest tests/test_auth.py -v
```

## 📁 Project Structure

```text
fastapi-tasks/
│
├── app/
│   ├── api/
│   │   ├── auth.py
│   │   └── tasks.py
│   │
│   ├── core/
│   │   ├── config.py
│   │   ├── security.py
│   │   └── database.py
│   │
│   ├── models/
│   │   ├── user.py
│   │   └── task.py
│   │
│   ├── schemas/
│   │   ├── user.py
│   │   └── task.py
│   │
│   ├── services/
│   │
│   └── main.py
│
├── tests/
│
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── .env.example
└── README.md
```

*Note: The structure above is a suggested representation. Keep the filenames consistent with your actual repository.*

## 🎯 Learning Outcomes

Through this project, you can gain practical experience with:

- Building RESTful APIs using FastAPI.
- Implementing JWT-based authentication.
- Working with PostgreSQL and SQLAlchemy.
- Performing CRUD operations.
- Validating API requests using Pydantic.
- Implementing filtering and pagination.
- Using Redis for rate limiting.
- Containerizing applications with Docker.
- Writing asynchronous tests using Pytest.

## 👨‍💻 Author

**Rajkumar Prajapati**

Aspiring Python Backend Developer

📍 Indore, Madhya Pradesh, India

📧 Email: rajkumarprajapatirehli@gmail.com

🔗 GitHub: [rajkumarprajapatirehli-gif](https://github.com/rajkumarprajapatirehli-gif)

🔗 LinkedIn: [Rajkumar Prajapati](https://www.linkedin.com/in/rajkumar-prajapati/)

---

⭐ If you find this project useful, consider giving it a star!

**Built with ❤️ using Python and FastAPI.**