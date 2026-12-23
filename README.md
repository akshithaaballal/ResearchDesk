# ResearchDesk

A research assistant web app. Enter a topic and get a structured brief from Google Gemini: title, overview, key concepts, key findings and follow-up questions.

## Features
- Structured research briefs, shown in a React chat-style interface
- Retries and fallback Gemini models when a request fails
- "Ask Docs" mode: upload a document and ask questions about it (needs a Cosmitude token)
- Optional Cosmitude Bridge integration, so forum users can send topics too

## Tech stack
React 19 and Vite (frontend), FastAPI (backend), Google Gemini API

## Run it locally
You need Python 3.10+, Node.js 22.12+ and a Gemini API key.

Backend:

    cd backend
    python -m venv .venv
    source .venv/bin/activate      # Windows: .venv\Scripts\activate
    pip install -r requirements.txt httpx python-multipart

Create `backend/.env`:

    GEMINI_API_KEY=your_key_here
    BRIDGE_MODE=local

Then start the API (it starts the research agent itself):

    uvicorn main:app --port 8000

Frontend, in a second terminal:

    cd frontend
    npm install
    npm run dev

Open the URL that Vite prints.

## How it works
React sends the topic to FastAPI, which queues it. The agent picks it up, calls Gemini, and posts the result back.

## Limitations
- Findings are AI-generated and come without sources. Verify them before relying on them.
- The frontend expects the API at `127.0.0.1:8000`.
- Built for local use; the API has no authentication of its own.
