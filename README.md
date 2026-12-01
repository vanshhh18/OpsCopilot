# OpsCopilot

**A tool-using business operations agent with human approval for write actions.**

OpsCopilot lets an operator ask natural-language questions about memberships, bookings, users, and revenue. It uses a LangGraph ReAct agent with Groq and separates read-only tools from actions that can change data.

> This is a demo project using synthetic seed data and a local SQLite database. Do not connect it to real customer or production systems without adding authentication, authorization, audit controls, and deployment hardening.

## What it demonstrates

- Natural-language routing to business tools.
- Read operations for dashboard summaries, revenue, users, memberships, and bookings.
- Write requests staged as pending actions.
- Explicit approve/reject tools before a staged write is executed.
- Input validation and edge-case evaluation.
- A FastAPI endpoint for agent chat.

## Architecture

```text
Client
  |
  v
FastAPI chat endpoint
  |
  v
LangGraph ReAct agent (Groq)
  |
  +---- Read tools ------> SQLAlchemy / SQLite
  |
  +---- Write request ---> Pending action
                               |
                         Human approval
                          /         \
                       Approve     Reject
                          |
                    Execute write
```

## Stack

| Layer | Technology |
|---|---|
| LLM | Llama 3.3 70B via Groq |
| Agent | LangGraph ReAct, LangChain |
| API | FastAPI, Uvicorn |
| Database | SQLAlchemy, SQLite |
| Validation | Pydantic |
| Demo data | Faker |

## Repository layout

```text
OpsCopilot/
├── backend/
│   ├── agent.py          # LangGraph agent setup
│   ├── api.py            # /chat endpoint
│   ├── app.py            # Basic health API
│   ├── config.py         # Environment configuration
│   ├── database.py       # SQLAlchemy engine and sessions
│   ├── models.py         # Database models
│   ├── schemas.py        # Request/response schemas
│   ├── tools.py          # Agent tools
│   ├── crud.py           # Database operations
│   ├── services.py       # Business logic
│   ├── prompt.py         # Agent instructions
│   ├── memory.py         # LangGraph checkpoint memory
│   ├── init_db.py        # Create database tables
│   └── seed_data.py      # Generate synthetic demo records
├── frontend/
│   └── streamlit_app.py  # Streamlit UI prototype
├── requirements.txt
└── README.md
```

## Setup

Use Python 3.10+.

```bash
# Clone the repository
git clone https://github.com/vanshhh18/OpsCopilot.git
cd OpsCopilot

# Create and activate a virtual environment
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

Create a `.env` file in the repository root:

```env
GROQ_API_KEY=your_groq_api_key
# Optional. Defaults to a local SQLite file in backend/
DATABASE_URL=sqlite:///hobbyfi.db
```

Never commit `.env`, database files, or real customer data.

## Initialize demo data

The database scripts use imports relative to the `backend/` directory. Run them from there:

```bash
cd backend
python init_db.py
python seed_data.py
```

**Warning:** `seed_data.py` drops and recreates the tables before inserting synthetic demo records. Do not run it against a database containing data you need to keep.

## Run the API

From the `backend/` directory:

```bash
uvicorn api:app --reload
```

The agent chat endpoint is `POST /chat` and accepts a JSON body:

```json
{
  "message": "Show today's revenue",
  "thread_id": "demo-session"
}
```

Open `http://127.0.0.1:8000/docs` for the interactive API documentation.

## Evaluation

The project README's recorded test run reports:

| Metric | Result |
|---|---:|
| Intent-to-tool accuracy | 100% (12/12 test queries) |
| Average response latency | ~1.5 seconds |
| Edge-case safe handling | 80% (4/5 cases) |

The edge-case run identified a phone-number format validation gap: malformed values could be staged as pending actions. Treat these numbers as results from a small project test suite, not a broad benchmark or production reliability guarantee.

## Current limitations

- The evaluation set is small and does not establish general tool-routing accuracy.
- Phone-number format validation was identified as incomplete in the recorded test run.
- The app is a local demo, not production-hardened.
- The Streamlit frontend file is currently a prototype; the documented runnable interface is the FastAPI API.
- Authentication, role-based access control, deployment security, and production observability need further work.

## Safety

- Use synthetic data only.
- Keep API keys in environment variables.
- Do not expose the local database or connect the agent to real customer accounts.
- Review every write-action path before connecting external systems.
