# FastAPI Social Media API
## Overview
This project is a REST API built with FastAPI.  
It allows users to register, authenticate, create posts, and interact with posts using a voting system.

The project demonstrates backend development concepts such as authentication, database integration, API design, and secure password handling.
## Features
- User registration
- JWT authentication
- Secure password hashing using bcrypt
- CRUD operations for posts
- Vote / like system
- PostgreSQL database integration
- REST API built with FastAPI
- Automatic API documentation
## Tech Stack
- Python
- FastAPI
- PostgreSQL
- SQLAlchemy
- Pydantic
- OAuth2 / JWT authentication
- Passlib (bcrypt)
- Uvicorn
## Project Structure
app/
 ├── main.py
 ├── database.py
 ├── models.py
 ├── schemas.py
 ├── oauth2.py
 ├── utils.py
 ├── config.py
 └── routers/
      ├── post.py
      ├── user.py
      ├── auth.py
      └── vote.py
## Installation

Clone the repository

```bash
git clone https://github.com/yourusername/your-repository.git
```

Move into the project directory

```bash
cd your-repository
```

Create a virtual environment

```bash
python -m venv venv
```

Activate the environment

Mac / Linux

```bash
source venv/bin/activate
```

Windows

```bash
venv\Scripts\activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

## Environment Variables

Create a `.env` file in the project root and add the following variables:

```
DATABASE_HOSTNAME=localhost
DATABASE_PORT=5432
DATABASE_PASSWORD=your_password
DATABASE_NAME=fastapi
DATABASE_USERNAME=postgres

SECRET_KEY=your_secret_key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

## Running the Application

Start the API server:

```bash
uvicorn app.main:app --reload
```

The API will run at:

```
http://localhost:8000
```

## API Documentation

FastAPI automatically generates interactive API documentation.

Swagger UI:

```
http://localhost:8000/docs
```

ReDoc:

```
http://localhost:8000/redoc
```

## Authentication

The API uses OAuth2 with JWT tokens.

Workflow:

1. Register a new user  
2. Login to receive an access token  
3. Use the token to access protected routes  

## License

This project was created for educational purposes.
