# Agentic AI – Day 1: First LLM Call with LangChain + Groq

**Notebook:** `agenticAI_Day1.ipynb`  
**Case study:** Sweet Crumbs Home Bakery assistant

## What this notebook does
Makes the first LLM calls through LangChain's `ChatGroq` wrapper, shapes the model's behaviour with a system prompt, and tries Groq's Prompt Guard model to score a prompt-injection attempt.

## Concepts covered
- Calling an LLM from Python with `langchain_groq.ChatGroq`
- Storing API keys with Google Colab Secrets
- System prompts with facts, rules and format constraints
- A reusable `ask(question)` helper
- Prompt-injection detection with `meta-llama/llama-prompt-guard-2-22m`

## How to run
1. Open the notebook in Google Colab.
2. Add a Colab Secret named `GROQ_API_KEY` and enable Notebook access.
3. Run cells in order.
4. The Prompt Guard cell also uses the Groq Python client. If needed, install `groq` and ensure the `GROQ_API_KEY` environment variable is available.

## Notes
- The notebook's first markdown cell contains a package import note; it is not executable.
- Never paste an API key directly into a notebook or commit it to GitHub.
