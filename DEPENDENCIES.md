# Dependency guide

This repository contains independent notebooks, not one application with a single compatible environment. **Do not install every package below into one environment by default.** Frameworks such as LangChain, LangGraph, CrewAI, AutoGen, and RAGAS evolve quickly and may impose conflicting version constraints. Prefer a separate virtual environment per topic or per notebook.

The package groups below are based on the notebooks' imports and installation cells. They are guidance, not a claim that the exact combinations have been tested together. The notebooks' own setup cells remain the most specific reference for each example.

## Notebook-to-package map

| Directory / notebooks | Main package groups | Notes |
|---|---|---|
| `01-foundations/` | `langchain`, `langchain-groq`, `langgraph`, `groq` | Agent basics and prompt chaining; one notebook also references `langchain_classic`. |
| `02-langchain-agents/agents_and_tools.ipynb` | `langchain`, `langchain-groq`, `groq`, `langchain-classic` | Tool-using agent examples. |
| `02-langchain-agents/builtin_tools.ipynb` | Above plus `langchain-community`, `langchain-experimental`, `duckduckgo-search` / `ddgs`, `wikipedia`, `numexpr` | Includes Python REPL and HTTP request tools; see security notes in README and notebook. |
| `02-langchain-agents/support_email_flow.ipynb` | `langchain-core` | Uses mocked CRM/order/policy functions; external LLM integration is optional/commented in the notebook. |
| `03-langgraph/` | `langgraph`, `langchain`, `langchain-groq`, `langchain-community`, `groq`, `ddgs`, `wikipedia` | Install only the additional tools used by the notebook you run. |
| `04-multi-agent-frameworks/autogen_multi_agent.ipynb` | `autogen-agentchat`, `autogen-ext[openai]`, `openai`, `groq` | AutoGen model-client examples; provider key is requested interactively. |
| `04-multi-agent-frameworks/crewai_multi_agent.ipynb` | `crewai`, `crewai-tools`, `litellm`, `langchain-community`, `ddgs` | CrewAI examples use Groq/LiteLLM and may install/update packages in the notebook. |
| `05-rag-and-data/multi_step_rag.ipynb` | `langchain`, `langchain-openai`, `langchain-community`, `langchain-groq`, `langgraph`, `faiss-cpu`, `rank-bm25`, `tiktoken`, `pypdf`, `python-docx`, `langchain-huggingface`, `sentence-transformers` | Includes PDF/DOCX ingestion and FAISS/BM25 retrieval examples. |
| `05-rag-and-data/rag_evaluation.ipynb` | `ragas`, `langchain`, `langchain-openai`, `langchain-community`, `faiss-cpu`, `datasets`, `scikit-learn` | HELM-related cells may require separate setup; some install commands are commented out. |
| `05-rag-and-data/database_agents.ipynb` | `openai`, `langchain`, `langchain-openai`, `langchain-community`, `langchain-text-splitters`, `faiss-cpu`, `rank-bm25`, `tiktoken`, `pypdf`, `python-docx`, `groq`, `langchain-groq`, `langgraph` | Also uses Python's built-in `sqlite3`. The notebook includes an older `langchain==0.2.16` install command; this may conflict with newer integrations. |
| `06-observability/tracing_agentops.ipynb` | `langsmith`, `langchain`, `langchain-openai`, `langchain-community`, `faiss-cpu`, `agentops`, `pyautogen`, `openai`, `sentence-transformers`, `langchain-huggingface`, `groq`, `langchain-groq`, `langgraph` | Requires provider credentials for tracing/model calls. |

## Common setup commands

Create a fresh environment for the notebook/topic, then install the packages listed in its row. For example, the LangGraph notebooks generally start with:

```bash
python -m pip install langgraph langchain langchain-groq groq
```

For a notebook that uses community search tools, add only what it imports, for example:

```bash
python -m pip install langchain-community ddgs wikipedia
```

For the AutoGen notebook, its setup cell currently uses:

```bash
python -m pip install -U "autogen-agentchat" "autogen-ext[openai]" groq
```

For CrewAI, follow the notebook's setup cell and install its tool extras only when needed:

```bash
python -m pip install -U crewai crewai-tools litellm
```

## Built-in and optional packages

- `sqlite3`, `os`, `typing`, `operator`, `asyncio`, `threading`, and `getpass` are part of the Python standard library.
- `IPython` is normally included with Jupyter/Colab.
- `google.colab` is available in Google Colab, not in a standard local Python environment.
- Some notebooks include optional/commented examples (for example, HELM or alternate model providers). Install those dependencies only if you enable those cells.

## Versioning guidance

The notebooks contain a mix of unpinned installs, upgrade commands, and one explicit older LangChain pin. A single global lockfile would be misleading and could make independent notebooks harder to run. For reproducible project releases, create a dedicated environment and lockfile after successfully testing that notebook, then record the Python and package versions used.

## Requirements files

The repository now includes a root `requirements.txt` for the local Jupyter environment and separate optional files under `requirements/` for notebook/topic dependencies. Install only the file for the notebook you intend to run, in a fresh virtual environment. For example:

```bash
python -m pip install -r requirements.txt
python -m pip install -r requirements/langgraph.txt
```

Available topic files: `foundations.txt`, `langchain-agents.txt`, `langgraph.txt`, `crewai.txt`, `autogen.txt`, `rag-retrieval.txt`, `rag-evaluation.txt`, `database-agents.txt`, and `observability.txt`.

These are convenience dependency lists derived from notebook imports and installation cells; they are not tested lockfiles. Package versions are intentionally mostly unpinned because the notebooks were authored against evolving framework APIs. Do not combine all topic files in one environment. In particular, keep CrewAI and AutoGen separate, and treat the legacy LangChain pin inside `database_agents.ipynb` as a potential compatibility issue. Verify versions and execute the notebook from top to bottom before relying on a particular environment.
