# 🎓 Student Support Chatbot: LangGraph + Ollama + SQLite

A **student-support chatbot** built with **[LangGraph](https://www.langchain.com/langgraph)** that sends each question down the right path: fee questions go to a **SQLite database**, course questions to a **knowledge base**, live-status questions to an **external API**, and everything else to a **general support** path. The final answer is written by a **local LLM running on Ollama**, so it's free and private, with no API keys needed. It all runs in a simple **Streamlit** app.

> 💬 *"How much fee is pending?"* (Student ID 101) → classified as **payment** → student record fetched from SQLite → *"Ravi Kumar has ₹2,500 pending..."*

---

## ✨ Features

- 🔀 **LangGraph routing**: a classifier node sends each question to the right branch using conditional edges
- 🗄️ **SQLite student database**: looks up fee paid, fee due, course, and batch time
- 📚 **Course knowledge base**: answers questions about the syllabus, duration, and projects (simplified RAG)
- 🌐 **External API node**: fetches live data over HTTP with `httpx`, with error handling
- 🎫 **General support fallback**: handles anything else with a support-ticket message
- 🦙 **Local LLM with Ollama**: no cloud API keys, runs fully on your machine
- 🐞 **Debug panel**: shows the chosen category and the context sent to the LLM

---

## 🏗️ Graph Workflow

```
                        ┌──────────────┐
                        │    START     │
                        └──────┬───────┘
                               ▼
                        ┌──────────────┐
                        │   classify   │   (keyword-based classifier)
                        └──────┬───────┘
          ┌──────────────┬─────┴────────┬───────────────┐
     payment         course            live          general
          ▼              ▼              ▼               ▼
   ┌────────────┐  ┌───────────┐  ┌───────────┐  ┌────────────┐
   │  database  │  │    rag    │  │    api    │  │  general   │
   │  (SQLite)  │  │ (course   │  │  (httpx)  │  │  (support  │
   │            │  │ knowledge)│  │           │  │   ticket)  │
   └─────┬──────┘  └─────┬─────┘  └─────┬─────┘  └─────┬──────┘
         └───────────────┴──────┬───────┴──────────────┘
                                ▼
                     ┌────────────────────┐
                     │  generate_answer   │   (Ollama LLM)
                     └─────────┬──────────┘
                               ▼
                        ┌──────────────┐
                        │     END      │
                        └──────────────┘
```

### Routing Rules

| Category | Keywords in the question | Node | Data Source |
|----------|-------------------------|------|-------------|
| 💰 `payment` | fee, payment, paid, pending amount, due | `database` | SQLite `students` table |
| 📚 `course` | course, topics, syllabus, learn, duration, project | `rag` | `knowledge/course_knowledge.py` |
| 🌐 `live` | live, api, external, service, status | `api` | `EXTERNAL_API_URL` |
| 💬 `general` | anything else | `general` | Support-ticket message |

> The keywords are checked **in this order**, so a question that contains both "fee" and "course" is treated as `payment`.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| [Python](https://www.python.org/) | Programming language |
| [LangGraph](https://www.langchain.com/langgraph) | Stateful graph workflow and routing |
| [Ollama](https://ollama.com/) + [langchain-ollama](https://pypi.org/project/langchain-ollama/) | Local LLM |
| [SQLite](https://www.sqlite.org/) | Student database |
| [httpx](https://www.python-httpx.org/) | External API calls |
| [Streamlit](https://streamlit.io/) | Web interface |
| [python-dotenv](https://pypi.org/project/python-dotenv/) | Loads settings from `.env` |

---

## 📁 Project Structure

```
Lang-Graph-App/
├── app.py                          # Streamlit UI
├── config/
│   └── settings.py                 # Loads settings from .env
├── database/
│   ├── db.py                       # Creates the students table and adds sample data
│   └── student_repository.py       # find_student() query
├── graph/
│   ├── student_support_graph.py    # Builds and compiles the LangGraph
│   └── router.py                   # Maps a category to the next node
├── nodes/
│   ├── classifier.py               # Keyword-based question classifier
│   ├── database_node.py            # Fetches the student's fee details
│   ├── rag_node.py                 # Returns the course knowledge
│   ├── api_node.py                 # Calls the external API
│   ├── general_node.py             # General / support-ticket fallback
│   └── answer_node.py              # Writes the final answer with the LLM
├── knowledge/
│   └── course_knowledge.py         # Course information text
├── llm/
│   └── ollama_client.py            # ChatOllama client
├── state/
│   └── chat_state.py               # Shared graph state (TypedDict)
├── students.db                     # SQLite database (created automatically)
└── requirements.txt                # Python dependencies
```

---

## 🧩 Graph State

Every node reads from and writes to a shared `ChatState`:

| Field | Type | Set by |
|-------|------|--------|
| `question` | `str` | User input |
| `student_id` | `int` | User input |
| `category` | `str` | `classify` |
| `context` | `str` | `database` / `rag` / `api` / `general` |
| `answer` | `str` | `generate_answer` |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- [Ollama](https://ollama.com/download) installed and running

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/Lang-Graph-App.git
cd Lang-Graph-App
```

### 2. Pull an Ollama model

```bash
ollama pull llama3.2
```

*(Any chat model works. Use the same name in `.env`.)*

### 3. Create and activate a virtual environment

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Create a `.env` file

Create a `.env` file in the project root:

```env
DB_NAME=students.db
OLLAMA_MODEL=llama3.2
OLLAMA_TEMPERATURE=0
EXTERNAL_API_URL=https://jsonplaceholder.typicode.com/todos/1
```

> `EXTERNAL_API_URL` should return JSON with `id`, `title`, and `completed` fields. [JSONPlaceholder](https://jsonplaceholder.typicode.com/) works well for testing.

### 6. Run the app

```bash
streamlit run app.py
```

The app opens at **http://localhost:8501**. The database and the sample student are created automatically on first run.

---

## 💡 Example Questions

Use **Student ID `101`** (the sample student: *Ravi Kumar*):

| Question | Route |
|----------|-------|
| How much fee is pending? | 💰 payment → database |
| What topics are covered in the course? | 📚 course → rag |
| What is the live service status? | 🌐 live → api |
| How do I reset my password? | 💬 general → support ticket |

Open the **Debug Information** panel to see which route was chosen and what context was sent to the LLM.

---

## ➕ Adding More Students

Add rows to the `students` table, for example with the [DB Browser for SQLite](https://sqlitebrowser.org/) or in Python:

```python
import sqlite3

conn = sqlite3.connect("students.db")
conn.execute(
    "INSERT INTO students VALUES (?, ?, ?, ?, ?, ?)",
    (102, "Priya Sharma", "GEN AI and Agentic AI with Python", 11500, 0, "9:00 AM IST"),
)
conn.commit()
conn.close()
```

---

## 🔮 Ideas for Improvement

- Replace the keyword classifier with an **LLM-based classifier**
- Replace the simplified RAG with a real vector store (Chroma, FAISS, or Pinecone)
- Handle unknown student IDs gracefully in the database node
- Actually create support tickets in the general node
- Add chat history using LangGraph checkpointers
- Show the graph visually using `graph.get_graph().draw_mermaid()`

---

## 🔒 Security

Add a `.gitignore`:

```gitignore
.env
venv/
__pycache__/
.idea/
```

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to fork the repo and open a pull request.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

⭐ If this project helped you learn LangGraph, give it a star!
