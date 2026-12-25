# ResumeIQ

AI-powered resume analyzer that compares your resume with a job description.

## Live Website

**[Open ResumeIQ](https://your-app-name.onrender.com)**

Hosted on a free server, so the first visit may take about a minute to load.

## Features

- Drag-and-drop PDF resume upload (up to 5 MB)
- ATS-style compatibility score
- Matched and missing skills
- Improvement suggestions, with optional Gemini AI tips
- Private report history with view and delete

## Tech Stack

| Part | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, FastAPI |
| PDF reading | PyMuPDF |
| Database | PostgreSQL (Neon), or SQLite locally |
| Hosting | Render |

## How the Score Works

`Score = 0.5 × Keyword coverage + 0.3 × Skills match + 0.2 × Experience`

This is an estimate from this project's own method, not a score from any company's ATS.

## Security

- Passwords are hashed with bcrypt
- Each user can access only their own reports
- Report contents are encrypted in the database
- Uploaded PDF files are not stored

## Run Locally

```bash
git clone https://github.com/RiteshRaghav04/ResumeIQ.git
cd ResumeIQ
pip install -r requirements.txt
python -c "from cryptography.fernet import Fernet; open('.env','x').write('DATA_KEY='+Fernet.generate_key().decode())"
python -m uvicorn app:app --reload
```

Then open http://127.0.0.1:8000

## Environment Variables

| Name | Purpose |
|---|---|
| `DATA_KEY` | Required. Encryption key for reports |
| `DATABASE_URL` | Database connection string (SQLite if not set) |
| `COOKIE_SECURE` | Set to `1` on the live server |
| `GEMINI_API_KEY`, `GEMINI_MODEL` | Optional AI tips (resume text is sent to Google) |

## Author

[Ritesh Raghav](https://github.com/RiteshRaghav04)
