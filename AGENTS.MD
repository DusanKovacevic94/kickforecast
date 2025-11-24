# KickForecast - Project Documentation for Agents

## Project Overview
KickForecast is a football prediction and analysis platform. It consists of a FastAPI backend for managing predictions and users, and a Next.js frontend for displaying content to end-users.

## Tech Stack

### Backend (`/kickforecast-backend`)
- **Framework**: FastAPI
- **Database**: PostgreSQL (accessed via SQLAlchemy ORM)
- **Migrations**: Alembic
- **Authentication**: OAuth2 with Password (hashing via Passlib/Bcrypt, JWT tokens)
- **Validation**: Pydantic
- **Key Files**:
    - `app/main.py`: Entry point.
    - `app/models.py`: SQLAlchemy database models.
    - `app/schemas.py`: Pydantic data schemas.
    - `app/routers/`: API route definitions.

### Frontend (`/kickforecast-frontend`)
- **Framework**: Next.js 16 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS 4
- **UI Library**: React 19
- **Key Files**:
    - `src/app/page.tsx`: Main landing page.
    - `src/lib/api.ts`: API client for backend communication.
    - `src/components/`: Reusable UI components.

## Domain Logic

### Users
- **Roles**: `admin`, `editor`.
- **Functionality**: Users can register, login, and manage posts based on their role.

### Posts (Predictions)
- **Content**:
    - `title`, `slug`, `content`, `summary`: Standard article fields.
    - `match_date`: Date and time of the football match.
    - `home_team`, `away_team`: Teams involved in the match.
    - `prediction`: The forecasted outcome.
    - `odds`: Betting odds associated with the prediction.
    - `is_published`: Visibility status.

## Development Guidelines

### Running with Docker (Recommended)
- **Start**: `docker-compose up --build`
- **Frontend**: `http://localhost:3000`
- **Backend**: `http://localhost:8000`
- **Database**: Auto-seeded on first run.

### Running Locally (Manual)
- **Backend**:
    - Install dependencies: `pip install -r requirements.txt`
    - Run server: `uvicorn app.main:app --reload`
    - Server URL: `http://localhost:8000`
    - API Docs: `http://localhost:8000/docs`

- **Frontend**:
    - Install dependencies: `npm install`
    - Run dev server: `npm run dev`
    - Server URL: `http://localhost:3000`

### Database
- **Docker**: Managed automatically.
- **Local**:
    - Use Alembic for schema changes:
        - Create migration: `alembic revision --autogenerate -m "message"`
        - Apply migration: `alembic upgrade head`

### API Communication
- The frontend uses a helper function `fetchAPI` in `src/lib/api.ts` to communicate with the backend.
- Ensure the backend is running when developing the frontend.
