# 🤖 Nibras CS Community Chatbot (ChatBot.V1)

A Flask-based AI tutoring microservice for the **Nibras** CS education platform. It answers student questions, routes them through the community Q&A database when a relevant match exists, and provides explainability (XAI), learning insights, and study-path generation — all backed by GPT-4o-mini.

---

## 💡 How It Works

### When a student asks a question, the bot:

```
User asks a question
        │
        ▼
┌────────────────────────────┐
│  1. Generate AI answer      │
│     (GPT-4o-mini)           │
│     + hints + tags + XAI    │
└────────────────────────────┘
        │
        ▼
┌────────────────────────────┐
│  2. Expand query if short   │
│     or written in Arabic    │
└────────────────────────────┘
        │
        ▼
┌────────────────────────────┐
│  3. Loop over corrected     │
│     tags → fetch community  │
│     questions per tag →     │
│     semantic search         │
└────────────────────────────┘
        │
   ┌────┴────┐
   │         │
Match      No match
found      found
   │         │
   ▼         ▼
"community_match"   "generated"
→ AI answer +       → AI answer +
  link to the          hints, ready
  matching             to use directly
  community Q&A
```

If the question is judged off-topic (non-CS), a secondary classifier double-checks it before the bot refuses to answer.

---

## 🔄 Flow Details

### ✅ Match found in the community DB (tag + semantic search)

The response includes the AI-generated answer **and** a pointer to the matching community question (id, vote/answer counts, matched tag, match score), so the frontend can offer the student both the fresh AI answer and the original community discussion.

### ❌ No match found

The response includes the AI-generated `answer`, **3 progressive hints**, corrected topic `tags`, and an `xai` block (see below) — no community reference is attached.

### 🧠 Explainability (XAI)

Every generated answer carries an `xai` object with:
- `reasoning` — why the AI answered the way it did
- `concepts_used` — CS concepts the answer relies on
- `might_be_unclear` — terms the student might not know

The `/api/explain` endpoint lets the frontend request a focused, beginner-friendly explanation of any individual term on demand.

---

## 📡 API Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `GET`  | `/` | Serves the chat UI (`templates/index.html`) |
| `POST` | `/api/ask` | Main chat endpoint: generates an AI answer, runs query expansion + tag-based semantic search against the community DB, returns `community_match` or `generated` |
| `POST` | `/api/answer-question` | Generates an AI answer for a specific community question and posts it back to the Nibras backend |
| `POST` | `/api/generate-for-matched` | Generates a fresh AI answer for a question that already matched a community entry |
| `POST` | `/api/explain` | XAI: explains a single term in simple language with an example |
| `POST` | `/api/insights` | Turns a student's tag/question-count stats into an AI-generated learning assessment (strengths, weaknesses, next actions) |
| `POST` | `/api/routing` | Generates a step-by-step study plan (4–8 ordered steps) for a stated learning goal |
| `GET`  | `/api/community` | Returns the cached list of community questions fetched from the Nibras backend |
| `GET`  | `/api/stats` | Returns total question count and how many have answers |
| `POST` | `/api/admin/cleanup-cache` | Removes stale entries from the local embedding cache that no longer correspond to live community questions |

All `POST` endpoints are rate-limited (10–30 requests/minute depending on cost) via `flask-limiter`, with a global default of 200/day and 50/hour per client.

---

## ⚙️ Core Logic

- **Tag correction (`correct_tags`)** — a large keyword map (OS, networks, security, algorithms, etc.) re-checks and fixes the topic tags GPT returns, using word-boundary regex matching so AI tagging mistakes don't break downstream search.
- **Query expansion (`expand_query`)** — short (≤4 words) or Arabic-language questions are rephrased into a full English CS question via GPT-4o-mini before semantic search, improving match quality against the (English) community database.
- **Semantic search (`_semantic_match` / `tag_loop_semantic_search`)** — community questions are embedded with `text-embedding-3-small`, compared via cosine similarity on both title and title+body text, with a title-word-overlap (Jaccard) bonus, and only counted as a match above a `0.55` similarity threshold. Tags are tried in order (top 3 AI tags) until a match is found.
- **Embedding cache** — embeddings are cached in a local SQLite database (`embeddings_cache.db`) keyed by question id + content hash, so unchanged community questions are never re-embedded.
- **Secondary CS classifier (`is_cs_related`)** — a lightweight fallback check that re-validates a question as CS-related before the bot gives a final refusal, reducing false "off-topic" rejections.

---

## 🗂️ Project Structure

```
├── app.py                      # Flask app: routes, AI logic, semantic search, caching
├── templates/
│   └── index.html              # Chat UI
├── requirements.txt            # Python dependencies
├── runtime.txt                 # Python version (for Railway)
├── Procfile                    # Process command for Railway/gunicorn
├── Dockerfile                  # Container build (Azure Container Apps)
├── .github/workflows/
│   └── deploy-azure.yml        # CI/CD: build + push image, deploy to Azure
├── .env.example                # Required environment variables
└── embeddings_cache.db         # SQLite embedding cache (created at runtime)
```

---

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-group/ChatBot.V1.git
   cd ChatBot.V1
   ```

2. **Set up environment variables**
   ```bash
   cp .env.example .env
   # then fill in OPENAI_API_KEY, AI_USER_ID, NIBRAS_API_URL
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the app**
   ```bash
   python app.py
   # or, like in production:
   gunicorn app:app
   ```

   The app listens on `PORT` (default `5000`).

### 🔑 Required Environment Variables

| Variable | Description |
|----------|--------------|
| `OPENAI_API_KEY` | OpenAI API key (required — app fails to start without it) |
| `AI_USER_ID` | ID used when posting AI-generated answers back to the Nibras backend |
| `NIBRAS_API_URL` | Base URL of the Nibras community backend (defaults to the Railway deployment) |
| `PORT` | Port the Flask/gunicorn server binds to (default `5000`) |

---

## 🐳 Deployment

- **Railway** — `Procfile` (`web: gunicorn app:app`) + `runtime.txt` (Python 3.11.7) for direct Railway deployment.
- **Docker / Azure Container Apps** — `Dockerfile` builds a `python:3.11-slim` image running `gunicorn` on port `5000`; `.github/workflows/deploy-azure.yml` builds and pushes the image to GHCR and updates the `nibras-chatbot-v1` Container App on every push to `main`.

---

## 🛠️ Tech Stack

- **Flask** — web framework and API
- **OpenAI (GPT-4o-mini, text-embedding-3-small)** — answer generation, query expansion, classification, embeddings
- **SQLite** — local embedding cache
- **NumPy** — cosine similarity computation for semantic search
- **flask-limiter** — per-endpoint rate limiting
- **Gunicorn** — production WSGI server
- **Docker / GitHub Actions** — containerized deployment to Azure Container Apps

---

## 👥 Community Database

Community questions/answers are fetched live from the Nibras backend (`NIBRAS_API_URL`) rather than stored locally, and cached in-memory for a short TTL to reduce redundant calls. The bot uses GPT-corrected tags plus semantic search over these live questions to decide whether a community match exists before falling back to a purely AI-generated answer.

---

## 📌 Notes

- The hints feature encourages learning by guiding users step-by-step before revealing the full answer.
- XAI fields (`reasoning`, `concepts_used`, `might_be_unclear`) are functional inputs (driving tag correction and the `/api/explain` flow), not just cosmetic output.
- `/api/insights` and `/api/routing` are general learning-analytics endpoints and are not tied to a specific question — they consume aggregate student stats or a stated goal.
