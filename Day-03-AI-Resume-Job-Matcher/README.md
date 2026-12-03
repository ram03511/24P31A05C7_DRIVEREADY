# Day 3 — AI Resume & Job Matcher

Compare a PDF resume with a job description using Python, LangChain and Groq.

## Features
- Upload and extract text from a PDF resume.
- Compare resume content with a pasted job description.
- Generate an approximate match score, matching/missing skills, strengths, improvements and interview topics.
- Export the report as JSON.

## Run
1. Open the notebook in Google Colab.
2. Add GROQ_API_KEY to Colab Secrets.
3. Run cells in order, upload a text-based PDF, and paste a job description.

**Stack:** Python, Colab, LangChain, Groq, pypdf.

The score is an AI estimate, not a hiring prediction. Verify all suggestions.