# ResumeIQ
## Run
1. pip install -r requirements.txt
2. Make a key: python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
3. Create a file named .env:

       DATA_KEY=paste-the-key
       # MySQL (create the database first). Leave out to use a local SQLite file.
       DATABASE_URL=mysql+pymysql://USER:PASSWORD@localhost/resumeiq
       # Optional AI tips
       GEMINI_API_KEY=your-key
       GEMINI_MODEL=a-current-model-name-from-Google-AI-Studio

4. uvicorn app:app --reload
5. Open http://127.0.0.1:8000

## Before going online
Use HTTPS, set COOKIE_SECURE=1, keep .env private and back up DATA_KEY (without it, reports cannot be read).
