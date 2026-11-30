# TalentLens — Resume Match

TalentLens is a small AI-assisted resume analysis app. Add one resume and a job description to see an estimated match score, matching and missing skills, experience and education notes, strengths, gaps, and a short summary.

The app is built with FastAPI and Python. It uses Groq's API with the `openai/gpt-oss-120b` model for structured analysis. The browser never receives the Groq API key.

## Features

- Upload one PDF or DOCX resume and paste a job description.
- Extract candidate, experience, education, and skill information.
- Review matching skills, gaps, strengths, and an overall match estimate.
- Use a responsive interface designed for desktop and mobile.
- Keep uploaded files in memory for the request; the app does not save them.

## Run locally on macOS

Install `uv` if needed, then run these commands from the project folder:

```bash
uv venv --python 3.12
source .venv/bin/activate
uv pip install -r requirements.txt
cp .env.example .env
```

Open `.env`, replace the example value with your Groq API key, and start the app:

```bash
uvicorn app:app --reload
```

Visit <http://127.0.0.1:8000> in your browser.

## Deploy to Vercel

The project includes Vercel configuration and can be deployed from a GitHub repository or from the Vercel CLI. Use the project folder as the Vercel root. Add `GROQ_API_KEY` in the Vercel project's **Settings → Environment Variables**, then deploy or redeploy. Do not commit `.env` or place the key in `index.html`.

For CLI deployment, from the project folder:

```bash
npm install -g vercel
vercel login
vercel
vercel env add GROQ_API_KEY --environment production,preview
vercel --prod
```

## Limits and privacy

- Uploads are limited to 3 MB and must be PDF or DOCX.
- Scanned PDFs without selectable text need OCR before upload.
- Resume and job description content are sent to Groq for analysis. Review the provider's terms and privacy settings before using real candidate information.
- Match scores are AI estimates. Use them as decision support, not as the sole basis for a hiring decision.

## Creator

**Udit Agarwal** — Software Engineer, learning AI Engineering and building practical AI projects.
