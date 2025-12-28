# CipherSQLStudio

A full-stack SQL learning platform with sandbox execution, intelligent hints, and interactive assignments.

## Features

- **SQL Sandbox** — Safe PostgreSQL environment for executing SQL queries
- **Monaco Editor** — Professional SQL editor with syntax highlighting
- **Intelligent Hints** — LLM-powered guidance for learning
- **Assignment Tracking** — Progress and completion monitoring
- **Responsive Design** — Works seamlessly on desktop, tablet, and mobile
- **Real-time Results** — Instant query execution and result display

## Tech Stack

**Frontend:** React 18, Vite, Monaco Editor, React Router, SCSS (BEM)  
**Backend:** Node.js, Express, PostgreSQL, MongoDB, LLM API Integration

## Prerequisites

- Node.js 18+
- PostgreSQL 12+
- MongoDB 5+
- npm or yarn

## Quick Start

### 1. Setup Backend

```bash
cd backend
npm install
cp .env.example .env
# Edit .env with your database credentials
npm run dev
```

Backend runs on `http://localhost:3000`

### 2. Setup Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on `http://localhost:5173`

## Configuration

### Backend `.env`

```env
PORT=3000
NODE_ENV=development

POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=cipher_sql_studio
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_password

MONGODB_URI=mongodb://localhost:27017
MONGODB_DB_NAME=cipher_sql_studio

LLM_API_KEY=your_api_key
LLM_MODEL=gpt-3.5-turbo
```

### Frontend `.env`

```env
VITE_API_URL=http://localhost:3000/api
```

## Project Structure

```
CipherStudio/
├── frontend/
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── pages/         # Page routes
│   │   ├── context/       # Auth/Theme context
│   │   ├── styles/        # SCSS (BEM)
│   │   └── App.jsx
│   └── package.json
├── backend/
│   ├── src/
│   │   ├── config/        # DB config
│   │   ├── controllers/   # API logic
│   │   ├── models/        # Data models
│   │   ├── routes/        # API endpoints
│   │   ├── services/      # LLM service
│   │   └── server.js
│   └── package.json
└── README.md
```

## API Endpoints

- `GET /api/assignments` — List all assignments
- `GET /api/assignments/:id` — Get assignment details
- `POST /api/execute-query` — Execute SQL query
- `POST /api/get-hint` — Get learning hint
- `POST /api/auth/login` — User login
- `POST /api/auth/signup` — User signup

See [backend/API.md](backend/API.md) for full documentation.

## Development

### Frontend
- Built with React 18 and Vite
- Styled with SCSS using BEM methodology
- Mobile-first responsive design

### Backend
- RESTful API with Express
- MongoDB for assignments/progress
- PostgreSQL sandbox for query execution
- LLM integration for hints

## Security

- SQL validation prevents dangerous operations
- Isolated PostgreSQL schemas per session
- CORS protection configured
- Secure authentication with JWT

## Troubleshooting

**Database connection error?**
- Ensure PostgreSQL and MongoDB are running
- Check credentials in `.env`

**Frontend can't reach API?**
- Verify backend is running on port 3000
- Check `VITE_API_URL` in frontend `.env`

**LLM hints not working?**
- Verify `LLM_API_KEY` is set
- Check API provider credentials

## License

ISC

---

Built for SQL learners.
