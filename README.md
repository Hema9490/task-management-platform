# Control Board: Full-Stack Task & Project Management Platform

**Live demo:** https://task-management-platform-1-nc28.onrender.com
**API health check:** https://task-management-platform-k6v1.onrender.com/api/health
(Free Render plan: the first load can take up to 50 seconds, and demo data resets when the backend restarts.)

![Dashboard](Screenshot%202026-12-08%20155448.png)

Create projects, add tasks with a status, priority and assignee, comment on tasks, and watch a live analytics dashboard: completion rate, average close time, weekly task trend and a priority breakdown.

## Stack

| Layer    | Tech |
|----------|------|
| Backend  | Python, Flask, SQLAlchemy (repository pattern), REST API |
| Frontend | React 18, Vite, Tailwind CSS, Recharts |
| Database | SQLite (swappable to Postgres through `DATABASE_URL`) |
| Testing  | Pytest, 25 API tests |
| DevOps   | Docker, Docker Compose, GitHub Actions CI, deployed on Render |

## Features

- Projects and tasks with full CRUD, validation and proper HTTP status codes
- Task status (todo, in progress, done), priority (low, medium, high) and assignee
- Comments on tasks, with cascading deletes
- Analytics endpoints: totals, completion rate, average close time, tasks per week, tasks by priority
- CI pipeline: backend tests, frontend build and Docker image builds on every push

## Project structure

    backend/
      app/models/       Project, Task, Comment (SQLAlchemy)
      app/routes/       Flask blueprints: projects, tasks, comments, stats
      app/repository.py Repository layer; routes never touch db.session directly
      app/config.py     Dev, test and prod configuration
      tests/            25 pytest tests
    frontend/
      src/pages/        Dashboard, Projects, ProjectDetail, TaskDetail
      src/components/   Navbar, StatCard, Badges
      src/api/client.js Central fetch wrapper
    docker-compose.yml
    .github/workflows/ci.yml

## Run locally

Backend:

    cd backend
    pip install -r requirements.txt
    python run.py          # http://localhost:5000

Frontend (new terminal):

    cd frontend
    npm install
    cp .env.example .env   # VITE_API_URL=http://localhost:5000
    npm run dev            # http://localhost:5173

Or with Docker:

    docker-compose up --build

## Run the tests

    cd backend
    pytest -v

## API overview

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET, POST | `/api/projects` | List or create projects |
| GET, PUT, DELETE | `/api/projects/<id>` | Get, update or delete a project |
| GET, POST | `/api/tasks` | List (filter by `project_id` or `status`) or create tasks |
| GET, PUT, DELETE | `/api/tasks/<id>` | Get, update or delete a task |
| GET, POST | `/api/tasks/<id>/comments` | List or add comments |
| GET | `/api/stats/overview` | Totals, completion rate, average close time |
| GET | `/api/stats/tasks-per-week` | Weekly task creation trend |
| GET | `/api/stats/by-priority` | Task count by priority |
| GET | `/api/health` | Health check |

## Known limitations and planned improvements

- No authentication yet: JWT login and role-based permissions are planned
- Pagination for list endpoints
- PostgreSQL in production (the live demo uses SQLite, so data resets on restart)
- TypeScript frontend

## License

MIT
