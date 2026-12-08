# HR Assistant – Document Persistence & RAG Pipeline

A Python-based conversational HR assistant built with **Chainlit** and **Poetry**, featuring persistent document storage and Retrieval-Augmented Generation (RAG) to index and query candidate resumes.

## Tech Stack
- **Language:** Python
- **UI & Chat Interface:** Chainlit
- **Dependency Management:** Poetry (`pyproject.toml`, `poetry.lock`)
- **Core Workflow:** Document persistence & semantic retrieval (RAG)

## Setup & Run
```bash
poetry install
poetry run chainlit run hr_assistant/app.py
