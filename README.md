# SkillMatch AI

A web app that checks a resume against industry skill requirements using rule-based scoring.

## Features
- Paste text or upload PDF, DOCX or TXT resumes
- Scores skills, experience, education, ATS format and impact
- Shows matched and missing skills, recommendations and a learning roadmap
- Covers 10 industries

## Tech stack
Next.js, React, TypeScript, PostgreSQL, Drizzle ORM

## Run locally
1. Install Node.js and PostgreSQL.
2. Create a database named `app_db`.
3. Create a `.env` file:
   ```
   DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@127.0.0.1:5432/app_db
   ```
4. In `drizzle.config.json`, use the same password in `url` (do not commit a real password).
5. Run:
   ```
   npm install
   npx drizzle-kit push
   npm run dev
   ```
6. Open http://localhost:3000
