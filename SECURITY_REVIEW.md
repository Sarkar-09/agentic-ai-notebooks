# Security review notes

Review scope: static inspection of notebook source and saved outputs in this repository. This is not a dynamic execution test, a complete secret-scanning guarantee, or a substitute for rotating any credential that may previously have been exposed.

## Changes made

- Replaced literal `YOUR_API_KEY` assignments with interactive `getpass` prompts in notebooks where a key was assigned directly.
- Replaced placeholder assignments to `OPENAI_API_KEY` and `LANGCHAIN_API_KEY` with secure prompts.
- Replaced the AgentOps placeholder key argument with a secure prompt.
- Removed a personal-name reference from a CrewAI comment.
- Removed three obsolete commented-out credential/code remnants from the CrewAI and Agentic AI Foundations notebooks; retained useful non-sensitive setup guidance.
- Re-scanned all 14 notebook code cells for commented-out API-key/token/secret assignments; none remain under the scan patterns used.
- Added explicit safety notes to the notebook demonstrating Python REPL/HTTP tools and the notebook demonstrating SQL-agent access.
- Expanded `.gitignore` to exclude local secrets, environments, caches, databases, and temporary files.

## Findings to understand before running

1. `02-langchain-agents/builtin_tools.ipynb` demonstrates `PythonREPLTool`, which executes Python code, and `RequestsGetTool` with `allow_dangerous_requests=True`. These tools can have significant side effects and should only be used in an isolated, controlled environment.
2. `05-rag-and-data/database_agents.ipynb` demonstrates an SQL agent and a custom SQL execution tool. Do not connect these examples to production databases without least-privilege access, query validation, limits, and auditing.
3. Several notebooks use third-party model, search, retrieval, or observability services. Inputs and retrieved content may be sent to those providers. Avoid confidential or personal data unless authorized.
4. The notebooks include `getpass` prompts and Colab-specific functionality. Review each cell before running it; a secure prompt does not make arbitrary notebook code safe.

## Credential rotation

If any real API key was ever present in a notebook that was shared, uploaded, or committed, revoke/rotate it at the provider. A new clean notebook version does not erase prior Git history or external copies. Before the first public push, run a dedicated secret scanner (for example, Gitleaks) over the full working tree and verify that the Git history contains no earlier credentials.

## Not verified

- No notebook was executed as part of this static review.
- No provider account or API key was tested.
- No guarantee is made that every possible secret format or sensitive value has been detected.
