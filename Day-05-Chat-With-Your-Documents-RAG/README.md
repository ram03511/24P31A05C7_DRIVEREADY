# Day 5 — Chat With Your Documents (RAG)

Ask questions about PDF documents using Retrieval-Augmented Generation.

## Features
- PDF loading and text extraction.
- Text chunking with overlap.
- Sentence-Transformer embeddings and Chroma vector search.
- Context-grounded question answering.
- Interactive question loop.

## Run
Open the notebook in Colab, add GROQ_API_KEY to Colab Secrets, run cells in order, upload a PDF, and ask questions. Type exit to stop.

**Stack:** Python, LangChain, Groq, Chroma, Sentence Transformers, pypdf.

Check generated answers against the original document.