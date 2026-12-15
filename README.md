# 🎯 AI Career Guidance Platform

An AI-powered **Career Guidance Platform** for engineering students in India, built with **Streamlit**, **LangGraph**, a **ReAct Agent**, **ChromaDB** (RAG), and **Groq (`openai/gpt-oss-20b`)**.

## ✨ Features

- **ReAct Agent + LangGraph Pipeline**: Combines a 4-tool ReAct agent (`search_career_knowledge`, `get_resume_info`, `classify_question`, `get_final_advice`) with a structured 5-node LangGraph workflow (`classify_query` → `retrieve` → `rerank` → `personalize` → `generate`).
- **Branch-Aware Hybrid Retrieval**: Detects engineering branches (`CSE`, `ECE`, `Mechanical`, `Civil`, `Electrical`, `Chemical`, `IT`) and prioritizes relevant career documents before LLM reranking.
- **Resume Personalization**: Upload a student resume (`.pdf` or `.txt`) to personalize career recommendations, skill gaps, and next steps.
- **Curated Engineering Knowledge Base**: Includes 15 structured career guides in `career_docs/` covering branches, Data Science/AI/ML, Software Engineering, Cybersecurity, Cloud/DevOps, Internships, Higher Education (GATE, M.Tech, MS, MBA), Free Resources, and Resume/Placement prep.
- **Guardrails**: Filters out non-career-related questions cleanly.

## 📁 Project Structure

```text
.
├── app.py                # Main Streamlit UI, ReAct agent, LangGraph pipeline & RAG logic
├── career_docs/          # 15 engineering career guidance knowledge base files (.txt)
├── requirements.txt      # Python dependencies
├── .env.example          # Environment variable template
├── .gitignore            # Git ignore rules (.venv, .env, chroma_db, __pycache__)
└── README.md             # Project documentation
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/mohanasrikolla/fourth.git
cd fourth
```

### 2. Create a Virtual Environment & Install Dependencies

```bash
python -m venv .venv
```

Activate the virtual environment:

- **Windows (PowerShell):**
  ```powershell
  .\.venv\Scripts\Activate.ps1
  ```
- **macOS / Linux:**
  ```bash
  source .venv/bin/activate
  ```

Install packages:

```bash
pip install -r requirements.txt
```

### 3. Configure Your Groq API Key

Get a free API key from [Groq Console](https://console.groq.com/), then copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

Add your key in `.env`:

```env
GROQ_API_KEY=gsk_your_actual_key_here
```

*(Alternatively, you can enter your Groq API key directly in the app's sidebar after launching.)*

### 4. Run the Application

```bash
streamlit run app.py
```

### 5. Usage

1. Click **📚 Load Career Documents** in the sidebar to index the 15 documents from `career_docs/` into ChromaDB.
2. *(Optional)* Upload your resume (`.pdf` or `.txt`) in the sidebar for personalized guidance.
3. Click any **Quick Question** or type your own career question and click **🎯 Get Advice**.

## 🛠️ Tech Stack

- **Frontend**: Streamlit
- **Agent & Orchestration**: LangGraph (`StateGraph`, `create_react_agent`), LangChain
- **LLM**: Groq (`openai/gpt-oss-20b` via `langchain-groq`)
- **Vector Store**: ChromaDB (`EphemeralClient`)
- **PDF Parsing**: `pypdf`
