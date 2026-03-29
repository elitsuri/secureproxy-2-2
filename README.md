# SecureProxy 2

> Network proxy with packet inspection, logging, and access policies

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
Rust, Tokio, PostgreSQL, Docker

## 🏗️ Architecture
Backend service with Rust, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/secureproxy-2
cd secureproxy-2

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
