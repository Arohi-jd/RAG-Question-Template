# RAG Application

A simple **Retrieval-Augmented Generation (RAG)** app built with **LangChain**, **FastAPI**, and plain **HTML/JS**.

Upload a PDF or text document, then ask questions — the app retrieves relevant chunks and uses an LLM to answer.

---

## Architecture

```
┌──────────┐       ┌──────────────┐       ┌────────────┐
│  Browser  │──────▶│   FastAPI     │──────▶│  LangChain │
│  (HTML)   │◀──────│   Backend     │◀──────│  + FAISS   │
└──────────┘       └──────────────┘       └────────────┘
                          │                       │
                     Upload doc              Groq + Hugging Face
                     /query                 (chat + embeddings)
```

### How RAG Works (simplified)

1. **Upload** — The document is split into small overlapping chunks.
2. **Embed** — Each chunk is converted to a vector using Hugging Face sentence-transformer embeddings.
3. **Store** — Vectors are stored in an in-memory FAISS index.
4. **Query** — The user's question is embedded, the top-k similar chunks are retrieved, and passed as context to the LLM which generates an answer.

---

## Setup

### 1. Clone / copy the project

```
RAG/
├── main.py              # FastAPI backend
├── static/
│   └── index.html       # Frontend
├── requirements.txt
├── .env.example
└── README.md
```

### 2. Create a virtual environment

```bash
cd RAG
python3 -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Set your Groq API key

```bash
cp .env.example .env
# Edit .env and paste your real Groq API key
```

### 5. Run the app

```bash
uvicorn main:app --reload
```

Open **http://127.0.0.1:8000** in your browser.

---

## Usage

1. Click **Upload** and select a `.pdf` or `.txt` file.
2. Type a question in the text box and click **Ask**.
3. The answer and source chunks will appear below.

---

## Key Concepts for Students

| Concept | Where in code |
|---|---|
| Document loading | `load_document()` — uses LangChain's `PyPDFLoader` / `TextLoader` |
| Text chunking | `build_vector_store()` — `RecursiveCharacterTextSplitter` |
| Embeddings | `HuggingFaceEmbeddings()` converts text → vectors |
| Vector store | `FAISS.from_documents()` — similarity search index |
| Retrieval chain | `RetrievalQA.from_chain_type()` — retrieves context + generates answer |
| API endpoint | FastAPI `@app.post("/query")` |

---

## Notes

- This uses **in-memory** FAISS — data is lost on restart.
- Uses `llama-3.3-70b-versatile` via Groq by default. Change the model in `get_qa_chain()` if needed.
- For production, add authentication, persistent storage, and rate limiting.

---

## Deploying to Render

1. Push this project to GitHub.
2. Create a new **Web Service** on Render and connect the repo.
3. Use the defaults from `render.yaml`, or set:
     - **Build command:** `pip install -r requirements.txt`
     - **Start command:** `uvicorn main:app --host 0.0.0.0 --port $PORT`
4. Add the environment variable:
     - `GROQ_API_KEY=<your-key>`
5. Deploy, then open the Render URL.

If you prefer Heroku, Railway, or Fly.io, the same start command works with a similar Python setup.
