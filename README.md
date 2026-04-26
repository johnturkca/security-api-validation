# Security API Validation Framework

A comprehensive API security validation framework built with **FastAPI**, **pytest**, and the **Page Object Model (POM)** pattern — providing full test coverage for JWT authentication, RBAC, rate limiting, schema validation, and token scope management.

## Features
- JWT Bearer token authentication
- Password hashing with bcrypt
- Role-based access control (RBAC)
- Scope-based permissions
- Rate limiting on all endpoints
- Input validation with Pydantic
- MongoDB database integration

## User Roles & Scopes

| Role  | Scopes                     | Permissions              |
|-------|----------------------------|--------------------------|
| Admin | read, write, delete, admin | Full access to all endpoints |
| User  | read, write                | Can read and create products |
| Guest | read                       | Read-only access         |

## API Endpoints

**Authentication**
- `POST /api/auth/register` — Register new user (5 req/min)
- `POST /api/auth/login` — Login and get JWT token (10 req/min)
- `GET /api/me` — Get current user info (50 req/min)

## Tech Stack
`Python` `FastAPI` `pytest` `JWT` `bcrypt` `MongoDB` `Docker`

## Run with Docker
```bash
docker-compose up --build
```

## Run Tests
```bash
pip3 install -r requirements.txt
pytest tests/ -v --html=reports/report.html
```

## Security Test Coverage
- Authentication bypass attempts
- Token expiry and refresh validation
- RBAC enforcement across all roles
- Rate limit threshold testing
- Schema injection and malformed payload handling
