# 🎙️ InterviewAI — AI-Powered Mock Interview Platform

> Practice technical interviews with real-time AI feedback powered by NLP, SBERT semantic analysis, and sentiment detection.

---

## 📌 Overview

**InterviewAI** is a full-stack web application that simulates technical job interviews and provides instant, detailed AI-driven feedback on your answers. You can respond by **typing** or **speaking**, and the system evaluates your answer across multiple dimensions — relevance, sentiment, vocabulary, clarity, and (for audio) speaking pace.

The stack combines a **React + Vite + TypeScript** frontend with a **FastAPI Python** backend, backed by **Supabase** for authentication and a curated question bank of 250+ questions.

---

## ✨ Features

- 🤖 **Semantic Relevance Scoring** — Uses SBERT (`all-MiniLM-L6-v2`) to measure how well your answer addresses the question
- 💬 **Sentiment Analysis** — Powered by `distilbert-base-uncased-finetuned-sst-2-english` to assess confidence and tone
- 🔑 **Keyword Matching** — Checks for domain-specific terminology with lemmatization support
- 📐 **Clarity Analysis** — Evaluates answer length, sentence structure, and filler word usage
- 🎤 **Audio Mode** — Record spoken answers; automatically transcribed via Google Speech Recognition and scored with WPM pace analysis
- 📊 **Session Dashboard** — Aggregated scores across an entire interview session
- 🔐 **Auth** — User sign-up, login, and profile management via Supabase
- 🗂️ **Question Categories** — Filter questions by category (Technical, Behavioral, etc.)

---

## 🏗️ Project Structure

```
nlp(project)/
├── analyzer.py              # Core NLP engine (SBERT, sentiment, keywords, clarity, audio)
├── question_bank.json       # Full question bank (~250+ questions with keywords & metadata)
├── question_bank_250.json   # Alternate curated set
├── test_cases_750.json      # Test cases for evaluation
├── weights.pkl              # Learned scoring weights (text & audio modes)
├── sbert_model.zip          # Pre-downloaded SBERT model (unzip before use)
├── sbert_model/             # ← Unzip target (created by you)
│
├── backend/
│   ├── app.py               # FastAPI server — routes, CORS, request models
│   └── requirements.txt     # Python dependencies
│
└── frontend/
    ├── index.html
    ├── vite.config.ts
    ├── package.json
    ├── .env                  # Supabase credentials (pre-filled)
    └── src/
        ├── App.tsx
        ├── main.tsx
        ├── index.css
        ├── pages/
        │   ├── HomePage.tsx
        │   ├── LoginPage.tsx
        │   ├── SignupPage.tsx
        │   ├── DashboardPage.tsx
        │   ├── InterviewPage.tsx
        │   ├── ResultsPage.tsx
        │   └── ProfilePage.tsx
        ├── components/
        │   ├── Navbar.tsx
        │   ├── InterviewCard.tsx
        │   ├── AnswerInput.tsx
        │   ├── ScoreGauge.tsx
        │   └── LoadingSpinner.tsx
        ├── hooks/
        │   └── useAuth.tsx
        └── services/
            ├── api.ts
            └── supabase.ts
```

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.9+**
- **Node.js 18+** and **npm**
- A **Supabase** project (credentials already configured in `frontend/.env`)

---

### Step 1 — Unzip the SBERT Model

> ⚠️ **This must be done before starting the backend.**

```bash
# In the project root
Expand-Archive -Path sbert_model.zip -DestinationPath .
```

This creates the `sbert_model/` directory that the analyzer loads at startup. If the folder is missing, the backend falls back to downloading `all-MiniLM-L6-v2` from HuggingFace automatically.

---

### Step 2 — Start the Python Backend

```bash
cd backend
pip install -r requirements.txt
uvicorn app:app --reload --port 8000
```

The backend will be available at **http://localhost:8000**

On first run, NLTK data (`stopwords`, `wordnet`, `punkt`) will be downloaded automatically.

---

### Step 3 — Start the React Frontend

Open a **new terminal**:

```bash
cd frontend
npm install
npm run dev
```

The frontend will be available at **http://localhost:5173**

---

## 🔌 API Reference

Base URL: `http://localhost:8000`

| Method | Endpoint           | Description                                                   |
|--------|--------------------|---------------------------------------------------------------|
| `GET`  | `/`                | Health check — returns status and number of loaded questions  |
| `GET`  | `/questions`       | Get random questions (`?category=Technical&count=7`)          |
| `POST` | `/analyze`         | Analyze a single question-answer pair                         |
| `POST` | `/analyze-session` | Batch-analyze a full interview session                        |

### `POST /analyze` — Request Body

```json
{
  "question_id": 42,
  "answer_text": "The STAR method stands for Situation, Task, Action, Result...",
  "input_mode": "text",
  "duration_seconds": 0.0,
  "audio_base64": null,
  "audio_format": "wav"
}
```

### `POST /analyze` — Response

```json
{
  "question": "Describe the STAR method.",
  "answer": "The STAR method stands for...",
  "input_mode": "text",
  "scores": {
    "semantic_relevance": 87.3,
    "sentiment": 74.1,
    "keyword_match": 60.0,
    "clarity": 91.5,
    "overall": 80.2
  },
  "sentiment_label": "POSITIVE",
  "matched_keywords": ["situation", "task", "action", "result"],
  "word_count": 45,
  "filler_count": 1,
  "audio_metrics": null,
  "feedback": [
    "Good job staying on topic.",
    "Confident and positive tone — great delivery.",
    "Good vocabulary. Consider also: structured, concise."
  ],
  "category": "Behavioral"
}
```

### `POST /analyze-session` — Request Body

```json
{
  "answers": [
    { "question_id": 1, "answer_text": "...", "input_mode": "text", "duration_seconds": 0 },
    { "question_id": 2, "answer_text": "...", "input_mode": "text", "duration_seconds": 0 }
  ]
}
```

---

## 🧠 Scoring Methodology

Each answer is evaluated on four (text mode) or five (audio mode) dimensions:

| Dimension           | Description                                                                          |
|---------------------|--------------------------------------------------------------------------------------|
| **Semantic Relevance** | Cosine similarity between SBERT embeddings of the question and answer            |
| **Sentiment**          | Confidence score from DistilBERT SST-2 (positive = high score)                  |
| **Keyword Match**      | Ratio of expected domain keywords found in the answer (with lemmatization)       |
| **Clarity**            | Composite of answer length appropriateness, sentence structure, and filler words |
| **Delivery** *(audio)* | Speaking pace (WPM) and filler-word ratio from transcribed audio                |

Final scores are weighted sums loaded from `weights.pkl` (separate weights for text and audio modes), scaled to 0–100.

---

## 🎤 Audio Mode

When `input_mode` is set to `"audio"`:

1. The base64-encoded audio blob is decoded and written to a temp file
2. Non-WAV formats are converted via `pydub`
3. Google Speech Recognition transcribes the audio
4. The transcript is analyzed identically to text mode, **plus** delivery metrics:
   - Words per minute (WPM) — optimal range: 100–150 WPM
   - Filler word count (`um`, `uh`, `like`, `basically`, etc.)

---

## 🛠️ Tech Stack

### Backend
| Library | Role |
|---|---|
| `FastAPI` | REST API framework |
| `Uvicorn` | ASGI server |
| `sentence-transformers` | SBERT semantic embeddings |
| `transformers` | DistilBERT sentiment analysis |
| `torch` | Deep learning backend |
| `nltk` | Tokenization, stopwords, lemmatization |
| `pydub` | Audio format conversion |
| `SpeechRecognition` | Google Speech-to-Text transcription |
| `numpy` | Numerical operations |

### Frontend
| Library | Role |
|---|---|
| `React 19` + `TypeScript` | UI framework |
| `Vite 8` | Build tool & dev server |
| `React Router v7` | Client-side routing |
| `@supabase/supabase-js` | Authentication & user management |
| `axios` | HTTP client for API calls |
| `Tailwind CSS v4` | Utility-first styling |

---

## 🔐 Authentication

Authentication is handled by **Supabase**. The app supports:
- Email/password sign-up and login
- Session persistence via Supabase client
- Protected routes using the `useAuth` hook

Supabase credentials are stored in `frontend/.env` and are already configured.

---

## 📦 Environment Variables

`frontend/.env`:
```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

---

## 🧪 Development Notes

- The `analyzer.py` file and `question_bank.json` are core to the scoring system — **do not modify** them unless you understand the impact on scoring weights.
- `weights.pkl` stores the trained coefficients for the scoring formula; regenerate it only if you retrain the model.
- The backend CORS policy allows `localhost:5173` and `localhost:5174` by default.
- To change the question count or category during an interview session, pass query parameters to `/questions`:  
  ```
  GET /questions?category=Technical&count=10
  ```

---

## 📄 License

This project is for academic and personal use.
