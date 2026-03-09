# PDF Query RAG — Intelligent Document Q&A System

A full-stack RAG (Retrieval Augmented Generation) application for intelligent PDF document analysis and Q&A. Upload any PDF, ask questions, get context-aware answers backed by actual document content.

## What It Does

- Upload a PDF → system extracts text, chunks it, and creates semantic embeddings
- Ask a question → retrieves relevant chunks via FAISS similarity search and generates an answer using GPT-4o-mini
- Every answer is grounded in the actual document content, not hallucinated

## Tech Stack

- **Backend:** FastAPI, Python
- **AI/RAG:** LangChain LCEL, OpenAI GPT-4o-mini, OpenAI Embeddings
- **Vector Store:** FAISS
- **Frontend:** Streamlit (drag-and-drop PDF upload + chat interface)
- **Validation:** Pydantic

## How It Works

```
PDF Upload → Text Extraction (PyPDF) → Recursive Chunking → OpenAI Embeddings → FAISS Vector Store
                                                                                        ↓
User Question → Semantic Search (top-k chunks) → LangChain LCEL Chain → GPT generates answer
```

## Project Structure

```
├── core/
│   ├── config.py          # Environment variables and settings
│   └── rag.py             # RAG pipeline — chunking, embeddings, retrieval, Q&A chain
├── backend/
│   └── main.py            # FastAPI server — upload and query endpoints
├── frontend/
│   └── app.py             # Streamlit UI — PDF upload + chat interface
└── uploads/               # Uploaded PDFs stored here
```

## Setup

**Prerequisites:** Python 3.10+, OpenAI API Key

```bash
git clone https://github.com/tanishq21-08/RAG-Document-Analyzer.git
cd RAG-Document-Analyzer
uv sync
```

Create a `.env` file:
```
OPENAI_API_KEY=sk-your-key-here
```

**Run the backend:**
```bash
uv run uvicorn backend.main:app --host localhost --port 8000 --reload
```

**Run the frontend (new terminal):**
```bash
uv run streamlit run frontend/app.py
```

Open http://localhost:8501, upload a PDF, and start asking questions.

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/upload` | Upload and process a PDF |
| POST | `/query` | Ask a question about the uploaded document |
| GET | `/health` | Health check |

## Key Design Decisions

- **Recursive chunking with overlap** — chunks are 1000 chars with 200 char overlap so context isn't lost at boundaries
- **FAISS over ChromaDB** — lightweight, in-memory, no external dependencies
- **LangChain LCEL** — composable chain syntax (`retriever | prompt | llm | parser`) keeps the pipeline clean and modular
- **Dual interface** — Streamlit for interactive use, FastAPI for programmatic access