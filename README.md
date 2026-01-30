# 🧠 SQL Agent with LangGraph, Ollama & Human-in-the-Loop

A **production-grade, local-first SQL agent** built using **LangGraph** and **Ollama**, designed for **safe, deterministic, and auditable database querying**.

This project intentionally avoids autonomous tool-calling. Instead, it follows a **graph-controlled execution model** where the LLM *advises* and the system *decides* — enabling **human approval, retries, and guardrails**.

---

## ✨ Key Features

* 🧩 **LangGraph-Orchestrated Agent** – Explicit state machine, no hidden control flow
* 🔐 **Human-in-the-Loop (HITL)** – SQL must be approved or edited before execution
* 🔁 **SQL Retry & Self-Correction** – Automatic repair on execution failures
* 🧼 **Deterministic SQL Generation** – Schema-grounded, temperature-controlled LLM
* 🧠 **Ollama (Local LLMs)** – No OpenAI or cloud dependency
* 📊 **Readable Result Formatting** – Clean output before explanation
* 🧪 **Notebook-Friendly** – Designed for Jupyter / Colab without magic

---

## 🏗️ Agent Architecture

The agent is implemented as a **LangGraph state machine**, not a monolithic agent.

### Execution Flow

```
User Question
   ↓
LLM (Generate SQL)
   ↓
Human Review (Approve / Edit / Reject)
   ↓
SQL Execution (with retry)
   ↓
Result Formatter
   ↓
LLM Explanation
```

---

## 🗺️ Graph Visualization

The following diagram represents the **exact runtime graph** used by the agent:

![LangGraph SQL Agent Flow](./assets/output.png)

**Node descriptions:**

* `llm_sql` – Generates strict SQLite SQL using schema grounding
* `human_review` – Pauses execution for human approval or correction
* `sql_tool` – Executes SQL with bounded retries and self-repair
* `formatter` – Converts raw SQL output into readable text
* `llm_explain` – Explains results in natural language

---

## 🔍 Why This Design?

### ❌ Why NOT Tool Calling (`bind_tools`)?

Most agent frameworks let the model directly call tools. This project **intentionally avoids that** because:

* Tool calling hides execution logic
* Human approval becomes impossible
* Retries and guardrails are harder
* Debugging is opaque

Instead, this agent follows:

> **LLM proposes → Graph decides → Tool executes**

This is safer, auditable, and production-aligned.

---

## ⚙️ Tech Stack

| Component     | Purpose                      |
| ------------- | ---------------------------- |
| **LangGraph** | Explicit agent orchestration |
| **LangChain** | Message & tool abstractions  |
| **Ollama**    | Local LLM inference          |
| **SQLite**    | Database backend (Chinook)   |
| **Python**    | Runtime                      |

---

## 📦 Installation

### 1️⃣ Prerequisites

* Python 3.9+
* Ollama installed and running

Pull a supported model:

```bash
ollama pull llama3.1:8b
# or
ollama pull ministral-3:3b
```

---

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Agent

1. Open `sql_agent.ipynb`
2. Run all cells in order
3. Enter a natural-language query when prompted
4. Review / edit the generated SQL
5. Approve execution
6. View formatted results and explanation

Example prompt:

```
Which 5 artists have the most tracks?
```

---

## 🧑‍⚖️ Human-in-the-Loop (HITL)

Before any SQL runs, the agent **pauses**:

* ✅ Approve → SQL executes
* ✏️ Edit → Correct SQL manually
* ❌ Reject → Execution stops

This makes the system suitable for:

* Internal analytics
* Healthcare / finance data
* Educational use
* Audited environments

---

## 🔁 SQL Retry & Self-Correction

If SQL execution fails:

1. The error is captured
2. The LLM is prompted to **repair only the SQL**
3. The query is retried (bounded)

This improves robustness without risking infinite loops.

---

## 🔐 Safety Guarantees

* No autonomous tool execution
* No schema hallucination
* No silent retries
* No hidden side effects
* Full human control

---

## 🚀 Extensibility

This architecture can be extended with:

* Streamlit UI for SQL approval
* Role-based access control
* Read-only query enforcement
* SQL audit logging
* Multi-turn conversational memory
* SQL-RAG (schema embeddings)

All without rewriting the core logic.

---

## 🧠 Design Philosophy

> **Treat the LLM as an advisor, not an operator.**

This project reflects modern agent design used in high-stakes systems where **control, observability, and safety** matter more than autonomy.

---

## 📜 License

MIT License — use freely, modify responsibly.

---

## 🤝 Acknowledgements

Inspired by:

* LangGraph design principles
* Local-first AI movement
* Practical agent engineering in regulated domains

---

**If you are building serious agents — this is the pattern to start from.**
