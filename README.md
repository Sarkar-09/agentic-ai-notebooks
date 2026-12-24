# Agentic AI Notebooks

A collection of independent Jupyter notebooks exploring LLM agents, tool use, orchestration frameworks, retrieval-augmented generation (RAG), multi-agent collaboration, and observability. Each notebook is a standalone learning or experimentation example; together, they provide a practical tour of common agentic-AI patterns.

> **Project status:** This is a learning and experimentation portfolio, not a production-ready agent platform. Some examples use simulated services or require provider accounts and API keys. Framework APIs and model availability change frequently, so individual notebooks may need dependency adjustments.

## What is included

| Area | Topics |
|---|---|
| Foundations | Agent concepts, custom tools, and sequential prompt chaining |
| LangChain agents | ReAct-style tool use, built-in tools, and a customer-support email workflow |
| LangGraph | Stateful graphs, tool-using agents, hotel-booking example, and supervisor-based multi-agent orchestration |
| Multi-agent frameworks | CrewAI role/task/crew orchestration and AutoGen agent teams |
| RAG and data | Multi-step/adaptive/hybrid retrieval, RAG evaluation, and database-connected agents |
| Observability | LangSmith tracing, RAG traces and evaluation datasets, and AgentOps demonstrations |

## Repository layout

```text
agentic-ai-notebooks/
├── 01-foundations/
├── 02-langchain-agents/
├── 03-langgraph/
├── 04-multi-agent-frameworks/
├── 05-rag-and-data/
├── 06-observability/
├── README.md
├── requirements.txt
├── requirements/             # topic-specific dependency lists
├── DEPENDENCIES.md
├── SECURITY_REVIEW.md
└── .gitignore
```

## Notebook guide

The descriptions below are based on the contents of each notebook. They describe the examples and workflows present in the code; they do not imply production deployment or capabilities that are not implemented.

### 01 — Foundations

| Notebook | What the implementation demonstrates | Main concepts / technologies |
|---|---|---|
| [Introduction to agentic AI](01-foundations/intro_to_agentic_ai.ipynb) | Introduces LangChain tools through small callable examples, including arithmetic and a product-stock lookup, then shows an LLM-backed agent selecting tools to answer requests. | LangChain `@tool`, tool schemas, Groq chat model, agent initialization, ReAct-style tool use |
| [Prompt chaining workflow](01-foundations/prompt_chaining.ipynb) | Builds a two-stage blog-generation workflow: one graph node creates an outline and a subsequent node uses that outline to draft the blog. Intermediate values are carried in a typed state. | LangGraph `StateGraph`, typed state, nodes, sequential edges, prompt chaining, Groq chat model |

### 02 — LangChain agents

| Notebook | What the implementation demonstrates | Main concepts / technologies |
|---|---|---|
| [Tool-using agents in LangChain](02-langchain-agents/agents_and_tools.ipynb) | Defines custom tools for arithmetic and text operations, then demonstrates an LLM agent choosing and invoking the appropriate tool for different prompts, including multi-step examples. | LangChain tools, `initialize_agent`, `ZERO_SHOT_REACT_DESCRIPTION`, ReAct reasoning loop, Groq chat model |
| [LangChain built-in agent tools](02-langchain-agents/builtin_tools.ipynb) | Compares several agent tools: Python REPL, DuckDuckGo search, Wikipedia, an LLM math chain, and URL fetching. It also combines tools and includes practice tasks. | LangChain agent/tool integration, Python REPL, web search, Wikipedia API, math chain, HTTP requests |
| [Customer-support email flow (LCEL)](02-langchain-agents/support_email_flow.ipynb) | Models a staged support-email process with functions for reading an email, checking CRM and order details, consulting refund policy, drafting a response, requesting manager approval, waiting for approval, and sending the reply. | LangChain Expression Language (LCEL), `RunnableLambda`, state passed between workflow steps, approval flow |

### 03 — LangGraph

| Notebook | What the implementation demonstrates | Main concepts / technologies |
|---|---|---|
| [First LangGraph workflows](03-langgraph/langgraph_basics.ipynb) | Starts with a graph-based BMI calculator that does not require an LLM, then builds a simple LLM question-answering graph to illustrate state and node execution. | LangGraph `StateGraph`, `START`/`END`, typed state, graph nodes and edges, Groq chat model |
| [Agents with LangGraph](03-langgraph/langgraph_agents.ipynb) | Progresses from basic graph concepts to a hotel assistant that can check room availability, look up prices, and confirm a booking. It adds conditional routing, a fourth calculation tool, and conversation memory using an in-memory checkpointer, with a SQLite persistence example discussed. | LangGraph state, conditional edges, `ToolNode`, tool calling, `MemorySaver`, thread IDs, hotel-booking workflow |
| [Multi-agent supervisor pattern](03-langgraph/multi_agent_supervisor.ipynb) | Implements a supervisor graph that routes work between specialist researcher and writer nodes, then extends the example with tool-enabled research and a reviewer node. | LangGraph supervisor pattern, shared message state, conditional routing, specialist nodes, DuckDuckGo and Wikipedia tools |

### 04 — Multi-agent frameworks

| Notebook | What the implementation demonstrates | Main concepts / technologies |
|---|---|---|
| [Multi-agent crews with CrewAI](04-multi-agent-frameworks/crewai_multi_agent.ipynb) | Builds crews from role-defined agents and tasks. Examples include a researcher/explainer crew, agents equipped with search and Wikipedia tools, and a content pipeline in which a researcher, writer, and editor work in sequence with task context. | CrewAI `Agent`, `Task`, `Crew`, `Process`, sequential task context, custom tools, LiteLLM/model configuration |
| [Multi-agent collaboration with AutoGen](04-multi-agent-frameworks/autogen_multi_agent.ipynb) | Demonstrates two-agent conversations, an assistant-and-critic loop, a coder-and-reviewer team, a three-agent research team, and a planner/worker/QA content pipeline using group chat. | Microsoft AutoGen AgentChat, `AssistantAgent`, `RoundRobinGroupChat`, termination conditions, team orchestration |

### 05 — RAG and data

| Notebook | What the implementation demonstrates | Main concepts / technologies |
|---|---|---|
| [Multi-step and adaptive retrieval](05-rag-and-data/multi_step_rag.ipynb) | Builds a document-based baseline RAG pipeline, then explores query decomposition, iterative retrieval, confidence-based routing, dynamic retrieval depth, hybrid dense/sparse retrieval, HyDE, RAG-Fusion, and step-back prompting. | LangChain, FAISS, embeddings, document splitting, BM25, adaptive retrieval, query transformation |
| [RAG evaluation with RAGAS and HELM](05-rag-and-data/rag_evaluation.ipynb) | Creates a small RAG pipeline and walks through manual faithfulness, answer relevance, context precision, and context recall checks, followed by a RAGAS evaluation example and a HELM-style robustness discussion/check. | FAISS, RAGAS, datasets, evaluation metrics, manual evaluation, HELM concepts and robustness checks |
| [Python agents with database access](05-rag-and-data/database_agents.ipynb) | Builds a tool-using agent with simple utility tools, creates a sample SQLite database, connects an agent to SQL data, adds a custom SQL-query tool, combines database and other tools, and demonstrates conversational history. | LangChain agents, SQLite, `SQLDatabase`, SQL agent toolkit, custom tools, `RunnableWithMessageHistory` |

### 06 — Observability

| Notebook | What the implementation demonstrates | Main concepts / technologies |
|---|---|---|
| [Tracing with LangSmith and AgentOps](06-observability/tracing_agentops.ipynb) | Configures LangSmith tracing for LLM calls, chains, and a FAISS-backed RAG pipeline; adds named/nested traces and a dataset-based evaluation workflow. It also demonstrates AgentOps instrumentation for an AutoGen two-agent conversation. | LangSmith, `@traceable`, RAG tracing, datasets and evaluation, AgentOps, AutoGen, latency/token/cost observability |

## Getting started

### Option 1: Google Colab

1. Open the notebook you want to run from GitHub.
2. Open it in Google Colab.
3. Run the installation cell(s) near the beginning of that notebook.
4. Provide required API credentials using the secure prompt or Colab Secrets, as described below.

### Option 2: Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Sarkar-09/agentic-ai-notebooks.git
   cd agentic-ai-notebooks
   ```

2. Create and activate a virtual environment:

   **Windows (PowerShell):**
   ```powershell
   py -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   **macOS/Linux:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install the base notebook environment with `python -m pip install -r requirements.txt`. Then install only the relevant topic file under `requirements/` (for example, `python -m pip install -r requirements/langgraph.txt`). See [DEPENDENCIES.md](DEPENDENCIES.md) for environment guidance. Do not install every topic file into one environment.
4. Start Jupyter:

   ```bash
   jupyter lab
   ```

The notebooks were developed in a Colab-oriented workflow. Local execution may require replacing Colab-specific helpers (for example, `google.colab.files` or `google.colab.userdata`) with local equivalents.

## API keys and secrets

**Never commit API keys, access tokens, passwords, `.env` files, or private datasets.** Several notebooks call hosted model or observability services and require credentials from the relevant provider.

- Where a notebook prompts with `getpass`, enter the key when prompted; input is not echoed in the notebook output.
- In Google Colab, you can store credentials in **Secrets** and retrieve them at runtime.
- For local development, set environment variables in your shell or use a local `.env` file that is excluded by `.gitignore`. Do not paste real credentials into notebook cells.
- If a key was ever committed or shared, revoke/rotate it at the provider; deleting it from the latest notebook version does not remove it from Git history.

Provider keys may be needed for Groq, OpenAI, LangSmith, or AgentOps depending on the notebook. Some examples can run without a hosted key or use mock/sample data.

## Safety considerations

These notebooks demonstrate agent tools and should be treated as untrusted-code experiments:

- The LangChain built-in tools notebook includes a Python REPL tool and an HTTP GET tool configured with `allow_dangerous_requests=True`. Python REPL can execute code, and HTTP tools can access external URLs. Use an isolated environment, restrict network access, and do not expose these tools to untrusted users.
- The database-agent notebook demonstrates natural-language-to-SQL and direct SQL execution. Use a disposable local database or a read-only, least-privilege account; do not connect the examples to production databases without query validation and access controls.
- The customer-support email notebook models a send/approval workflow; treat external sending actions as side effects and require explicit authorization before connecting a real email service.
- Review model-generated actions before allowing file, network, email, database, or other side-effecting operations.
- Do not upload proprietary data, personal information, or confidential business content to third-party model providers without authorization.

## Limitations and reproducibility

The notebooks are independent demonstrations rather than a single installable Python package. Framework APIs and model availability change frequently; package versions are not globally pinned in this repository. Consult each notebook's installation cells and [DEPENDENCIES.md](DEPENDENCIES.md). Notebooks have not all been executed end-to-end in a clean, reproducible environment, so successful execution may require dependency or API updates. Some workflows use illustrative/sample data or simulated process steps and should not be interpreted as production integrations.

## License

No license is currently specified. Unless a license is added, standard copyright applies; others should not assume they have permission to reuse or redistribute the code.
