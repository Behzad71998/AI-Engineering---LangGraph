# AI-Engineering---LangGraph

# LangGraph Tool-Calling Chatbot

A chatbot built with [LangGraph](https://langchain-ai.github.io/langgraph/) and a Groq-hosted LLM (`openai/gpt-oss-20b`). The model can decide on its own when to call tools: web search, Wikipedia, a calculator, a date/time lookup, a notes manager, and a loan calculator.

The project lives in one Jupyter notebook (`Chatbot_using_Langgraph_assignment.ipynb`) and is designed to run in **Google Colab**.

---

## Features

| Tool | Name(s) in code | What it does |
|---|---|---|
| Web search | `TavilySearch` | Searches the web via Tavily (top 2 results) |
| Wikipedia | `WikipediaQueryRun` | Looks up Wikipedia articles (top 2 results, 1000 chars each) |
| Calculator | `add`, `sub`, `multiply`, `div`, `power` | Basic arithmetic; `div` handles division by zero |
| Date and time | `get_current_datetime` | Current date, day and time for any IANA timezone (e.g. `Asia/Karachi`) |
| Notes | `save_notes`, `list_notes`, `search_notes`, `delete_note` | Persistent notes stored in `note_store.json` |
| Loan calculator | `calculate_loan_emi` | Monthly payment estimate from amount, interest rate and tenure |

## How it works

The graph has two nodes:

```
START → tool_calling_llm ──(tool call requested?)──► tools
              ▲                                         │
              └─────────────────────────────────────────┘
                     (no tool call → END)
```

1. `tool_calling_llm` sends the conversation to the LLM (with all tools bound via `bind_tools`).
2. `tools_condition` checks the reply. If the model asked for a tool, the flow goes to the `tools` node (`ToolNode`); otherwise the graph ends.
3. Tool results are appended to the conversation and sent back to the LLM, which loops until it has a final answer.

---

## Setup

### 1. Prerequisites

- A Google account to use [Google Colab](https://colab.research.google.com/)
- A **Groq API key**: https://console.groq.com/keys
- A **Tavily API key**: https://app.tavily.com/

### 2. Open the notebook

Upload `Chatbot_using_Langgraph_assignment.ipynb` to Colab (File → Upload notebook).

### 3. Add your API keys as Colab Secrets

Click the 🔑 **Secrets** icon in the left sidebar and add two secrets, enabling **Notebook access** for each:

| Secret name | Value |
|---|---|
| `GROQ_AF` | your Groq API key |
| `tavily` | your Tavily API key |

The first cell reads them like this:

```python
import os
from google.colab import userdata
os.environ["GROQ_API_KEY"]   = userdata.get("GROQ_AF")
os.environ["TAVILY_API_KEY"] = userdata.get("tavily")
```

If you choose different secret names, change them in that cell.

> **Running outside Colab?** Replace the `userdata.get(...)` calls with environment variables:
> `export GROQ_API_KEY=...` and `export TAVILY_API_KEY=...`

### 4. Install dependencies

Run the install cells in the notebook, or install manually:

```bash
pip install -q langgraph langchain langchain-community langchain-groq \
               langchain-tavily python-dotenv ipython typing_extensions
pip install -U wikipedia langchain-community
```

### 5. Run the cells in order

Run the notebook top to bottom. The key stages are:

1. Load keys and imports
2. Define the graph state
3. Create the LLM (`ChatGroq` / `init_chat_model`)
4. Define the tools (Tavily, Wikipedia, calculator, date/time, notes, loan)
5. Bind the tools to the LLM (`llm.bind_tools(tools)`)
6. Build and compile the graph (`StateGraph` → `compile()`)

---

## Usage

### Test a tool on its own

Each tool can be called directly with `.invoke()`:

```python
print(power.invoke({"x": 2, "y": 3}))                           # 8.0
print(get_current_datetime.invoke({"timezone": "Asia/Karachi"}))
print(calculate_loan_emi.invoke({"loan_amount": 100000,
                                 "interest_rate": 10,
                                 "loan_tenure": 12}))
```

### Chat with the agent

After compiling the graph, send it a message:

```python
result = graph.invoke({"messages": [("user", "What is 12.5 multiplied by 8?")]})
print(result["messages"][-1].content)
```

### Example prompts

- *"What is LangChain?"* → Tavily or Wikipedia
- *"Who founded Wikipedia?"* → Wikipedia
- *"What is 15% of 2400?"* → calculator tools
- *"What day and time is it in Karachi?"* → `get_current_datetime`
- *"Save a note titled Groceries: milk, eggs, bread"* → `save_notes`
- *"Show all my notes"* / *"Search notes for milk"* / *"Delete note 1"*
- *"Monthly payment on a 100000 loan at 10% over 12 months?"* → `calculate_loan_emi`

### Where notes are stored

Notes are saved to `note_store.json` in the Colab working directory. Colab storage is temporary, so download the file or mount Google Drive if you want to keep your notes between sessions.

---

## Project structure

```
.
├── Chatbot_using_Langgraph_assignment.ipynb   # all code
├── note_store.json                            # created on first saved note
└── README.md
```

## Known issues and tips

- **State key name.** LangGraph's prebuilt `ToolNode` and `tools_condition` look for a state key called `messages`. The notebook's `State` class currently names it `message`. Rename it to `messages` (in `State`, `chatbot`, and `tool_calling_llm`) before invoking the graph, or the tool loop will raise a "No messages found" error.
- **Loan calculator.** `calculate_loan_emi` prints its result and returns `None`, so the LLM never receives the answer. Change the `print(...)` to a `return f"..."` string. Its formula is also a simple flat-interest estimate (principal ÷ months plus one month's interest on that share), not the standard reducing-balance EMI formula.
- **Power tool docstring** says "square" but computes `x ** y`.
- **Date format.** `get_current_datetime` uses `%y` (two-digit year); use `%Y` for a four-digit year.
- `langchain-community` shows a deprecation warning for the Wikipedia tool. It still works.
- Groq free-tier rate limits may produce errors if you send many requests quickly; wait a moment and retry.

## Tech stack

Python 3.13 · LangGraph · LangChain · Groq (`openai/gpt-oss-20b`) · Tavily · Wikipedia API · Google Colab
