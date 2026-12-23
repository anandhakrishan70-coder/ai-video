# KAK AI VIDEO

**Imagine It. Describe It. Generate It.**

KAK AI VIDEO is a React and FastAPI AI video platform for text, voice, image, and reference-video workflows.

## Project structure

```text
ai video/
├── frontend/           # React + Vite interface
├── backend/            # FastAPI demo API
├── .env.example        # Environment variable template
└── README.md
```

## Install

### Frontend

```powershell
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

### Backend

From the project root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r backend\requirements.txt
python -m uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

API documentation is available at `http://localhost:8000/docs`.

## Real generation setup

- Set `KAK_AI` on the FastAPI server to an OpenAI API key with video API access.
- Set `OPENAI_VIDEO_MODEL` if a different supported video model should be used.
- Voice input uses the browser Web Speech API when available.
- Generated videos are downloaded through the authenticated backend proxy.

## Production integration

1. Create a Supabase project and configure Auth, PostgreSQL, and Storage.
2. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` to the frontend environment.
3. Keep provider API keys only in backend environment variables.
4. Replace `/api/generate` in `backend/main.py` with a queued provider adapter.
5. Use Supabase signed URLs for uploaded sources and generated outputs.
6. Add server-side usage limits, authentication checks, and provider failure handling.
