# Agentic Patient Analyzer

A LangGraph agent that answers plain-English questions about patient data. It reads the database schema, writes a SQL query, runs it on PostgreSQL, rewrites the query if the database rejects it, and summarizes the result.

Ask a question such as:

```
give me the address for patientId 402?
```

and the agent returns the generated SQL, the rows from the database and a short summary.

## How it works

```mermaid
flowchart TD
    A[user_input] --> B[schema_understanding]
    B --> C[generate_sql]
    C --> D[query_db]
    D -- success --> G[summarize]
    D -- "error, fewer than 3 retries" --> E[sql_correction]
    E --> F[increment_retry]
    F --> D
    D -- "error, 3 retries used" --> H[retry_limit]
    H --> G
    G --> I([END])
```

| Node | What it does |
| --- | --- |
| `user_input` | Takes the user's question into the graph state |
| `schema_understanding` | Reads tables, columns and data types from `information_schema` and formats them for the prompt |
| `generate_sql` | Asks the LLM to turn the question into a SQL query, using the live schema as context |
| `query_db` | Runs the query with SQLAlchemy and records either the rows or the database error |
| `sql_correction` | Sends the failed query and the database error back to the LLM to get a corrected query |
| `retry_limit` | Stops after 3 failed attempts and returns a clear message |
| `summarize` | Asks the LLM to summarize the result in plain language |

The shared state is a Pydantic model (`PatientVisitState`) that carries the question, the SQL, the result, the summary, the schema, the retry count and the last database error.

## Tech stack

- **Orchestration:** LangGraph (`StateGraph` with conditional edges)
- **LLM:** OpenAI `gpt-3.5-turbo` through `langchain-openai`
- **Database:** PostgreSQL through SQLAlchemy and `psycopg2`
- **State:** Pydantic
- **Language:** Python 3.10

## Project structure

```
├── main.py                 # Entry point: runs one question through the graph
├── graph.py                # LangGraph definition, edges and retry logic
├── state.py                # PatientVisitState (shared graph state)
├── db/
│   └── connect.py          # SQLAlchemy connector
├── nodes/
│   ├── user_input.py
│   ├── schema_understanding.py
│   ├── generate_sql.py
│   ├── query_db.py
│   ├── sql_correction.py
│   ├── summarize.py
│   └── validate_sql.py     # LLM-based SQL validation (currently disabled)
├── app.py                  # Streamlit UI (work in progress)
└── requirements.txt
```

## Setup

Python 3.10 is required.

```bash
git clone https://github.com/Aniketjadon14/Agentic-patient-analyzer.git
cd Agentic-patient-analyzer

python3.10 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```
DATABASE_URL=your_postgres_connection_string
OPENAI_API_KEY=your_openai_api_key
```

## Run

```bash
python main.py
```

Change the question in `main.py` (`input_text`) to ask something else. Each step prints its output to the console: the schema, the generated SQL, the database result and the summary.

## Notes

- The agent runs SQL written by an LLM, so connect it with a **read-only** database user.
- The schema is read at run time, so the agent works against any tables in the `public` schema without code changes.
- The Streamlit UI in `app.py` adds suggested follow-up questions. It depends on two modules that are not in this repository yet, so use `main.py` for now.

## Roadmap

- Finish the Streamlit UI with suggested questions
- Re-enable SQL validation before execution
- Flag abnormal clinical values and raise alerts
