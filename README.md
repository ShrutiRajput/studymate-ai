# StudyMate AI

**Chat with your notes.** Upload PDFs, lecture slides, or notes. Ask questions and get answers that cite the exact page. Then turn any document into flashcards and quizzes in one click.

> Status: in active development. See the [roadmap](#roadmap) for progress.

<!-- Add once deployed:
**Live demo:** https://studymate-ai.vercel.app
![StudyMate demo](docs/demo.gif)
-->

---

## Features

- **Upload & ingest:** PDF, DOCX, TXT and Markdown. Text is extracted, split into chunks, embedded, and stored for search.
- **Chat with citations:** ask anything about your documents. Answers stream in live and link back to the source page.
- **Flashcards:** auto-generated Q&A cards from any document, with simple spaced-repetition review.
- **Quizzes:** multiple-choice quizzes with explanations and a score history.
- **Workspaces:** group documents by subject (e.g. "DBMS", "Operating Systems") and chat across a whole subject.
- **Auth:** sign in so each user's documents stay private.

## Tech Stack

| Layer | Tech |
|---|---|
| Frontend | Next.js (App Router), TypeScript, Tailwind CSS, shadcn/ui |
| API / Web backend | Next.js route handlers (auth, CRUD, uploads) |
| AI service | Python, FastAPI (ingestion, embeddings, RAG, generation) |
| Database | PostgreSQL + pgvector (Supabase) |
| Storage | Supabase Storage (original files) |
| Auth | Supabase Auth (or NextAuth) |
| LLM | Any chat model API (OpenAI, Anthropic, Gemini), behind one interface |
| Deploy | Vercel (web) · Render / Railway (AI service) |

## Architecture

```
            ┌──────────────┐       upload / chat        ┌──────────────────┐
 Browser ──▶│  Next.js app │ ─────────────────────────▶ │  FastAPI service │
            │  (UI + API)  │ ◀──── streamed answer ──── │  (RAG pipeline)  │
            └──────┬───────┘                            └────────┬─────────┘
                   │ auth, documents, chats                      │ chunks + embeddings
                   ▼                                             ▼
            ┌─────────────────────────────────────────────────────────────┐
            │            PostgreSQL + pgvector  ·  File storage           │
            └─────────────────────────────────────────────────────────────┘
```

**How a question is answered (RAG):**
1. Embed the user's question.
2. Find the most similar chunks with pgvector (cosine similarity), filtered to the user's workspace.
3. Send those chunks plus the question to the LLM with instructions to answer only from them and cite pages.
4. Stream the answer back, with clickable citations.

## Data Model (first version)

```
users        (id, email, created_at)
workspaces   (id, user_id, name)
documents    (id, workspace_id, title, file_url, status, page_count)
chunks       (id, document_id, page, content, embedding vector(1536))
chats        (id, workspace_id, title)
messages     (id, chat_id, role, content, citations jsonb)
flashcards   (id, document_id, front, back, due_at, ease)
quizzes      (id, document_id, questions jsonb, score)
```

## Roadmap

**Milestone 1: Foundation (week 1)**
- [ ] Next.js + Tailwind setup, landing page, auth
- [ ] Supabase project: tables, storage bucket, pgvector extension
- [ ] FastAPI service skeleton with a health check, deployed

**Milestone 2: Ingestion (week 2)**
- [ ] File upload, then text extraction (pypdf / python-docx)
- [ ] Chunking with overlap; keep page numbers
- [ ] Generate embeddings, store in `chunks`
- [ ] Document status: `processing` → `ready` / `failed`

**Milestone 3: Chat with citations (week 3)**
- [ ] Vector search endpoint
- [ ] Prompt that forces grounded answers with citations
- [ ] Streaming responses to the UI
- [ ] Chat history saved per workspace

**Milestone 4: Study tools (week 4)**
- [ ] Flashcard generation (structured JSON output) + review screen
- [ ] Quiz generation + scoring + history

**Milestone 5: Polish & ship (week 5)**
- [ ] Rate limiting and file-size limits
- [ ] Empty, loading and error states; mobile layout
- [ ] Evaluation: a small set of test questions to check answer quality
- [ ] Deploy, record demo GIF, write a blog post / LinkedIn post about what you learned

**Stretch ideas**
- Hybrid search (keyword + vector) and re-ranking
- YouTube lecture / audio transcription as a source
- Shareable public decks
- An "exam mode" agent that builds a study plan up to an exam date

## Getting Started

```bash
# 1. Clone
git clone https://github.com/ShrutiRajput/studymate-ai.git
cd studymate-ai

# 2. Web app
cd web
cp .env.example .env.local   # Supabase URL/keys, AI service URL
npm install
npm run dev

# 3. AI service (new terminal)
cd ai-service
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env         # LLM API key, database URL
uvicorn app.main:app --reload
```

## Project Structure

```
studymate-ai/
├── web/            # Next.js app (UI, auth, API routes)
├── ai-service/     # FastAPI (ingestion, embeddings, RAG, generation)
├── supabase/       # SQL migrations
└── docs/           # screenshots, demo GIF, architecture notes
```

## What I'm Learning

- Designing a RAG pipeline: chunking strategy, embeddings, vector search
- Getting reliable structured output from LLMs (flashcards, quizzes)
- Streaming AI responses end to end
- Splitting a product into a web app and a separate AI service

## Author

**Shruti Rajput** · [LinkedIn](https://www.linkedin.com/in/shruti-rajput-693a9a24a/) · [Email](mailto:shrutii.r111@gmail.com)
