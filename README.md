# 🎯 AI Resume Analyzer

An AI-powered resume analyzer that matches your resume against a job description and gives detailed feedback.

**Free Agensi skill:** CV Match Score and Missing Skills

Resume upload karo, job description paste karo, match score aur missing skills milenge.

## Features
- Upload PDF or DOCX resume
- Paste any job description
- Get an AI-powered match score (0-100%)
- See matched and missing skills
- Get strengths and improvement suggestions
- Beautiful dark UI with animated score chart

## Tech Stack
- **Frontend:** React, Recharts, Lucide Icons
- **Backend:** Flask, Python
- **AI:** Groq API (Llama 3.3 70B)
- **Libraries:** PyPDF2, python-docx

## Setup

You need Python 3.10+ and Node.js. Start the backend first, then the frontend in a second terminal.

### Backend

```bash
cd backend
python -m venv venv
```

Activate the virtual environment:

```bash
# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

Install dependencies and add your Groq API key to a `.env` file in `backend/`:

```bash
pip install -r requirements.txt
```

```text
GROQ_API_KEY=your_key_here
```

Run Flask:

```bash
python app.py
```

### Frontend

```bash
cd frontend
npm install
npm start
```

Open http://localhost:3000 in your browser. Keep the backend running while you use the app, otherwise analysis requests will fail.

## How to Use
1. Upload your resume (PDF or DOCX)
2. Paste a job description
3. Click Analyze Resume
4. Get your match score and detailed feedback

## Built by
Muhammad Ubaid Idrees, BS AI Student
Dawood University of Engineering & Technology, Karachi