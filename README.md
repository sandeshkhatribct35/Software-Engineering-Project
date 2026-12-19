# FairShare API

**A REST API for managing shared group expenses and simplifying debt settlement.**

When friends share expenses during trips, household arrangements, or group purchases, keeping track of who paid what is only half the problem. The real challenge is figuring out who owes whom and how to settle everything with the fewest possible transactions.

**FairShare** solves this problem by recording shared expenses, calculating each member's net balance, and generating an optimized settlement plan that minimizes the number of payments required to settle group debts.

A solo Software Engineering laboratory project built around clean architecture, financial precision, automated testing, and practical REST API design.

**Project specification:** [`GUIDE.md`](GUIDE.md)

---

## ✨ Features

### 1. Group and Member Management
- Create and manage expense-sharing groups.
- Add and list group members.
- Remove members who have no outstanding financial involvement.
- Retrieve detailed group information.

### 2. Flexible Expense Splitting

Supports two expense-sharing methods:

- **Equal Split:** Automatically distributes an expense equally among selected members.
- **Exact Split:** Allows users to specify individual contributions or shares.

All calculations preserve exact monetary precision.

For example, splitting ₹1,000 equally among three people produces:

| Member | Share |
|---|---:|
| Member A | ₹333.34 |
| Member B | ₹333.33 |
| Member C | ₹333.33 |
| **Total** | **₹1,000.00** |

The remaining paisa is distributed deterministically to ensure that the individual shares always equal the original expense.

### 3. Net Balance Calculation

Calculates the financial position of every group member.

- **Positive balance:** The group owes the member money.
- **Negative balance:** The member owes money to the group.
- **Zero balance:** The member has no outstanding balance.

The sum of all member balances in a group is always zero.

### 4. Optimized Settlement Plan

Generates a practical payment plan using a greedy settlement algorithm.

The algorithm repeatedly matches the largest debtor with the largest creditor until all outstanding balances are settled.

For a group of *n* members, the algorithm requires no more than *n − 1* payments.

This also eliminates unnecessary circular transactions.

### 5. Settlement Tracking

- Record payments between group members.
- Update outstanding balances after settlements.
- Retrieve settlement history.

### 6. Group Summary

Provides an overview of group finances, including:

- Total group expenditure.
- Amount paid by each member.
- Amount owed by each member.
- Current financial balances.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.12 | Core programming language |
| FastAPI | REST API development |
| SQLAlchemy 2 | Database ORM |
| Pydantic v2 | Request validation and data schemas |
| PostgreSQL 16 | Relational database |
| pytest | Automated testing |
| Ruff | Linting and code formatting |
| Docker Compose | Containerized development environment |
| GitHub Actions | Continuous integration |

### Financial Precision

Financial accuracy is a core design requirement.

FairShare uses:

- Python `Decimal` for monetary calculations.
- PostgreSQL `NUMERIC(12,2)` for database storage.
- JSON strings for monetary values in API requests and responses.

Floating-point arithmetic is never used for monetary calculations.

---

## 🚀 Getting Started

### Prerequisites

Docker is the only requirement for the recommended setup.

### 1. Clone the Repository

```bash
git clone <repository-url>
cd fairshare
```

### 2. Start the Application

```bash
docker compose up --build -d
```

### 3. Verify the API

```bash
curl http://localhost:8000/
```

Expected response:

```json
{
  "status": "ok",
  "service": "fairshare-api",
  "version": "1.0.0"
}
```

### 4. Explore the API

Open the interactive API documentation:

**http://localhost:8000/docs**

To stop the application and remove its containers and database volume:

```bash
docker compose down -v
```

**Warning:** The `-v` option also deletes the database volume and its stored data.

---

## 💻 Local Development Without Docker

A running PostgreSQL instance is required. You can use the database service from the existing Docker Compose configuration:

```bash
docker compose up -d db
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux/macOS:**

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements-dev.txt
```

Configure environment variables:

```bash
cp .env.example .env
```

Start the development server:

```bash
uvicorn app.main:app --reload
```

The API will be available at:

```text
http://localhost:8000
```

---

## 📡 API Documentation

FairShare provides automatically generated API documentation through FastAPI.

| Documentation | Endpoint |
|---|---|
| Swagger UI | `/docs` |
| ReDoc | `/redoc` |
| OpenAPI Schema | `/openapi.json` |
| Written API Reference | `docs/API.md` |

### Available Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Health check |
| POST | `/api/v1/groups` | Create a group |
| GET | `/api/v1/groups` | List groups |
| GET | `/api/v1/groups/{group_id}` | Retrieve group details |
| PATCH | `/api/v1/groups/{group_id}` | Update group information |
| DELETE | `/api/v1/groups/{group_id}` | Delete a group and its data |
| POST | `/api/v1/groups/{group_id}/members` | Add a member |
| GET | `/api/v1/groups/{group_id}/members` | List group members |
| DELETE | `/api/v1/groups/{group_id}/members/{member_id}` | Remove an uninvolved member |
| POST | `/api/v1/groups/{group_id}/expenses` | Record an expense |
| GET | `/api/v1/groups/{group_id}/expenses` | List expenses |
| GET | `/api/v1/expenses/{expense_id}` | Retrieve expense details |
| DELETE | `/api/v1/expenses/{expense_id}` | Delete an expense |
| GET | `/api/v1/groups/{group_id}/balances` | Calculate member balances |
| GET | `/api/v1/groups/{group_id}/settlement-plan` | Generate settlement plan |
| POST | `/api/v1/groups/{group_id}/settlements` | Record a settlement |
| GET | `/api/v1/groups/{group_id}/settlements` | List settlements |
| GET | `/api/v1/groups/{group_id}/summary` | Retrieve group financial summary |

Every API error follows a consistent response structure:

```json
{
  "detail": "Group 7 does not exist",
  "code": "GROUP_NOT_FOUND"
}
```

The committed OpenAPI schema can be regenerated using:

```bash
python scripts/export_openapi.py
```

---

## 🏗️ Project Architecture

The project follows a layered architecture that separates HTTP handling, business logic, data access, and database models.

```text
app/
├── routers/        # HTTP endpoints and response handling
├── schemas/        # Pydantic request and response schemas
├── services/       # Core business logic
├── repositories/   # Database queries and persistence
├── models/         # SQLAlchemy database models
├── errors.py       # Domain exceptions and error codes
├── config.py       # Environment-based configuration
└── main.py         # Application entry point
```

### Architectural Principle

One of the central design decisions is keeping the business logic independent of the web framework and database.

The `services/` layer does not import FastAPI or SQLAlchemy.

This separation provides several benefits:

- Business logic can be tested independently.
- Database implementation details do not affect financial calculations.
- Individual components are easier to maintain.
- Future changes can be introduced without unnecessarily modifying unrelated layers.

For example, expense splitting, balance calculation, and settlement planning are implemented as independent Python logic rather than being embedded inside API endpoints.

---

## 🧪 Testing and Code Quality

The project includes unit tests and integration tests to validate its functionality.

### Run Unit Tests

Tests pure business logic without requiring a database:

```bash
pytest tests/unit
```

### Run the Complete Test Suite

```bash
pytest
```

Integration tests require a PostgreSQL database named `fairshare_test`.

Create it using:

```bash
docker compose exec db psql -U fairshare -d fairshare -c "CREATE DATABASE fairshare_test;"
```

Alternatively, configure a different database using `TEST_DATABASE_URL`.

### Generate a Coverage Report

```bash
pytest --cov=app --cov-report=term-missing --cov-report=html
```

Open the generated report on Windows:

```bash
start htmlcov/index.html
```

### Linting and Formatting

Check code quality:

```bash
ruff check .
```

Verify formatting:

```bash
ruff format --check .
```

---

## ⚙️ Continuous Integration

GitHub Actions automatically validates the project on every push and pull request.

The CI pipeline includes two primary jobs:

**1. Test**
- Runs linting checks.
- Verifies code formatting.
- Executes the complete test suite against PostgreSQL.
- Enforces a minimum test coverage threshold of 90%.
- Uploads coverage reports as downloadable artifacts.

**2. Docker**
- Builds the application image.
- Starts the Docker Compose environment.
- Performs an API health check.
- Shuts down the test environment.

This helps maintain code quality and catches regressions before changes are integrated.

---

## 🔧 Configuration

The application uses environment variables for configuration.

| Variable | Default | Description |
|---|---|---|
| `DATABASE_URL` | `postgresql+psycopg://fairshare:fairshare@localhost:5432/fairshare` | Application database connection |
| `TEST_DATABASE_URL` | Same host, `fairshare_test` database | Test database connection |
| `LOG_LEVEL` | `INFO` | Logging verbosity |
| `ECHO_SQL` | `false` | Enables generated SQL logging |

No production credentials are committed to the repository.

The `.env` file is excluded through `.gitignore`, while `.env.example` provides local development configuration.

---

## 🔒 Scope and Design Decisions

FairShare deliberately focuses on expense management and settlement calculations rather than attempting to become a complete financial platform.

The following features are outside the current project scope:

- User authentication and authorization.
- Frontend or mobile application.
- Multi-currency conversion.

These exclusions are documented in Section 4.2 of [`GUIDE.md`](GUIDE.md).

---

## 📚 Project Documentation

Additional documentation is available within the repository:

| File | Description |
|---|---|
| [`GUIDE.md`](GUIDE.md) | Original project specification |
| [`docs/API.md`](docs/API.md) | API endpoint reference and examples |
| [`PROJECT_NOTES.md`](PROJECT_NOTES.md) | Development history and implementation notes |

---

## 🎯 Project Objective

FairShare demonstrates the practical application of software engineering principles through the development of a reliable expense-sharing backend.

The project emphasizes:

- RESTful API design.
- Separation of concerns and clean architecture.
- Accurate monetary calculations.
- Database design and persistence.
- Algorithmic problem-solving.
- Automated testing and continuous integration.
- Maintainable and well-documented code.

**FairShare makes splitting expenses easier by turning complicated group debts into a simple, minimal settlement plan.**
