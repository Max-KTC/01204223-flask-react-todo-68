# Flask + React Todo App

A full-stack todo list with user accounts, built for the course 01204223 at Kasetsart University.

## Features

- Register and log in with JWT authentication (passwords hashed with bcrypt)
- Create, complete and delete todos (viewing the list requires login)
- Add comments to a todo
- Protected routes on the frontend
- Database migrations with Flask-Migrate / Alembic
- Automated tests for backend and frontend, run on every push with GitHub Actions

## Tech stack

| Part | Tools |
|---|---|
| Backend | Python, Flask, Flask-SQLAlchemy, Flask-JWT-Extended |
| Frontend | React 19, Vite, React Router |
| Database | SQLite (default) |
| Testing | pytest, Vitest, React Testing Library |
| CI | GitHub Actions |

## Run it locally

**Backend**
```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
flask --app main db upgrade
flask --app main run
```

**Frontend**
```bash
cd frontend
npm install
npm run dev
```

**Tests**
```bash
cd backend && pytest
cd frontend && npm test
```
