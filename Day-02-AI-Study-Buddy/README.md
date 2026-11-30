# Day 2 — AI Study Buddy 🎓

A beginner-friendly AI tutor built in Google Colab with Python, LangChain, and Groq.

## Features
- **Explain:** Step-by-step explanations with simple analogies and examples.
- **Quiz:** One question at a time, with instructions to wait for the learner's answer.
- **Flashcards:** Generates five short, memorable flashcards.
- **Study Plan:** Creates a practical plan with sessions, breaks, practice, and revision.
- **Visual:** Uses diagrams, flowcharts, tables, and ASCII visuals where helpful.
- **Conversation memory:** Remembers recent turns and can be cleared.
- **Learning progress:** Records topics, confidence ratings (1–5), and timestamps in a JSON file.

## Tech Stack
- Python
- Google Colab
- LangChain
- LangChain-Groq
- Groq API

## Run in Google Colab
1. Open the notebook.
2. Install the listed dependencies.
3. In Colab, add a secret named `GROQ_API_KEY` containing your Groq API key.
4. Run the notebook cells in order.
5. Select a learning mode and start chatting.

> Keep API keys private. Do not hard-code or commit your API key.

## Current Project Status
This is a learning project in progress. Quiz mode currently relies on the model instructions; programmatic answer evaluation and scoring can be added in a later iteration.

