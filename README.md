# CareerPilot AI

CareerPilot AI is a multi-agent career preparation platform built around a FastAPI backend, a React frontend, and a set of specialized AI agents that collaborate to analyze resumes, generate interview questions, evaluate answers, and produce career guidance.

The repository contains three parts:

- `backend/`: FastAPI application with resume parsing, ATS analysis, interview generation, evaluation, and feedback workflows.
- `frontend/`: React + Vite dashboard for the user interface.
- `server/`: Legacy Node.js/Express backend for auth and MongoDB-based user management.

## Overview

The main application flow is:

1. Upload a resume PDF.
2. Extract and analyze the resume.
3. Generate ATS recommendations.
4. Optionally start a mock interview.
5. Evaluate answers and generate feedback.

The FastAPI backend calls Hugging Face Inference Providers for LLM-powered analysis, stores resume records in MongoDB, and exposes endpoints used by the React frontend.

## System Architecture

The backend is organized as a multi-agent workflow. Each agent owns one stage of the pipeline and passes structured output to the next stage.

```mermaid
flowchart LR
    A[Resume Upload] --> B[Resume Agent]
    B --> C[ATS Agent]
    C --> D{Start Interview?}
    D -- Yes --> E[Interviewer Agent]
    E --> F[Evaluator Agent]
    F --> G[Feedback Agent]
    D -- No --> G
    G --> H[Final Career Report]
```

### Agent Responsibilities

| Agent | Responsibility | Output |
|---|---|---|
| Resume Agent | Extracts text from a PDF and converts it into structured resume data | Name, email, skills, education, experience, projects, strengths, weaknesses, suggestions |
| ATS Agent | Reviews the structured resume for ATS compatibility | Missing keywords, formatting feedback, ATS score, optimized summary |
| Interviewer Agent | Generates role-aware interview questions from the resume and selected interview type | Question list and interview session data |
| Evaluator Agent | Scores and reviews interview answers | Per-question scores, strengths, mistakes, and improvements |
| Feedback Agent | Combines resume, ATS, and evaluation results into a career plan | Final assessment, skill gaps, learning recommendations, roadmap |

### Orchestration Modes

- **API workflow**: The FastAPI app handles upload, interview, evaluation, and feedback through HTTP endpoints.
- **Graph workflow**: `backend/graph/langgraph_flow.py` provides a LangGraph-based pipeline for the same multi-agent sequence.
- **Manual workflow**: `backend/graph/flow.py` provides a simpler, dependency-light CLI flow.

## Features

- Resume PDF upload and text extraction
- Structured resume analysis
- ATS optimization and scoring
- Mock interview generation
- Answer evaluation and feedback generation
- Dashboard views for resumes, interviews, evaluation, and feedback
- Auth pages and protected routes in the frontend
- Optional speech-to-text and text-to-speech in interview flows
- Multi-agent orchestration with dedicated agent modules for each stage
- Structured JSON outputs between stages for predictable downstream processing

## Tech Stack

| Area | Technology |
|---|---|
| Backend API | FastAPI, Uvicorn |
| AI / LLM | Hugging Face Inference Providers |
| Data | MongoDB |
| Frontend | React, Vite |
| Styling | Tailwind CSS |
| HTTP Client | Fetch / Axios |
| Optional legacy server | Node.js, Express, Mongoose |

## Project Structure

```text
CareerPilot_AI/
├── README.md
├── .env
├── backend/
│   ├── api/
│   │   └── main.py
│   ├── agents/
│   ├── graph/
│   ├── models/
│   ├── temp/
│   ├── main.py
│   └── requirements.txt
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
└── server/
    ├── src/
    ├── package.json
    └── .env
```

## Prerequisites

Before running the app, make sure you have:

- Python 3.10 or newer
- Node.js 18 or newer
- npm installed
- MongoDB installed and running locally
- A Hugging Face access token with Inference Providers permission

## Setup

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd CareerPilot_AI
```

### 2. Create and activate a Python virtual environment

macOS / Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Install backend dependencies

```bash
pip install -r backend/requirements.txt
```

### 4. Install frontend dependencies

```bash
cd frontend
npm install
cd ..
```

### 5. Create the root `.env` file

The FastAPI backend reads environment variables from the repository root first, so the main `.env` file should live here:

```env
HUGGINGFACEHUB_API_TOKEN=hf_your_token_here
```

Optional variables used by the backend email flow:

```env
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password
EMAIL_FROM=CareerPilot AI <noreply@example.com>
FRONTEND_URL=http://localhost:5173
```

### 6. Optional frontend `.env`

If you want to override the backend URL used by the React app, create `frontend/.env`:

```env
VITE_API_URL=http://localhost:8000
```

If this file is missing, the frontend defaults to `http://localhost:8000`.

## Running the Application

### 1. Start MongoDB

Make sure your local MongoDB service is running before starting the backend.

### 2. Start the FastAPI backend

From the repository root:

```bash
source venv/bin/activate
uvicorn backend.api.main:app --reload --host 0.0.0.0 --port 8000
```

Backend docs:

- API base: `http://localhost:8000`
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

### 3. Start the frontend

In a separate terminal:

```bash
cd frontend
npm run dev
```

The Vite dev server usually runs on `http://localhost:5173`.

## Optional: Legacy Node.js Server

The `server/` directory contains a separate Express backend. It is not required for the main FastAPI + React flow, but you can run it if you need the legacy auth API.

```bash
cd server
npm install
npm run dev
```

Use `server/.env` for its configuration. Typical values include:

```env
MONGODB_URI=mongodb://localhost:27017/careerlens_ai
JWT_SECRET=your_jwt_secret_key_here
PORT=5000
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password_here
EMAIL_FROM=CareerPilot AI <noreply@careerpilot.ai>
```

## API Endpoints

### Auth and profile

- `POST /auth/login`
- `POST /auth/signup`
- `POST /update-profile`

### Resume and feedback workflow

- `POST /upload-resume`
- `GET /resumes?user_id=...`
- `POST /start-interview`
- `POST /answer-question`
- `POST /previous-question`
- `GET /get-feedback?session_id=...`
- `GET /session-status?session_id=...`

### Dashboard and history

- `GET /interviews?user_id=...`
- `GET /dashboard-data?user_id=...`
- `GET /interview/{interview_id}`

## Frontend Routes

### Public

- `/` — Landing page
- `/login` — Login form
- `/signup` — Signup form

### Protected

- `/dashboard`
- `/resumes`
- `/ats-analysis`
- `/interviews`
- `/evaluation`
- `/feedback`
- `/settings`

## Notes

- The backend loads environment files in this order: root `.env`, `backend/.env`, then `server/.env`.
- For the main app, the root `.env` is the recommended location for `HUGGINGFACEHUB_API_TOKEN`.
- The resume upload flow requires a Hugging Face token with permission to call Inference Providers.
- PDFs must contain extractable text. Scanned or image-only PDFs may fail unless OCR is added.
- Voice features in the frontend work best in Chrome or Edge.

## Troubleshooting

### Resume upload returns 500

Most commonly this means the Hugging Face token is missing the required Inference Providers permission. Create a new token, update the root `.env`, and restart the backend.

### MongoDB connection errors

Confirm that MongoDB is running locally and reachable at the default address used by the backend.

### Frontend cannot reach the API

Check that the backend is running on port 8000 and that `VITE_API_URL` points to the correct server if you created `frontend/.env`.

### Voice input or speech output does not work

Allow microphone access in the browser and use a browser that supports the Web Speech APIs.

## License

No license file is currently included in this repository.
