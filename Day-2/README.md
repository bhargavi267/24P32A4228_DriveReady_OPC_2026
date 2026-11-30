# Agentic AI – Day 2: Python Foundations for Agents + the OpenAI SDK on Groq

**Notebook:** `agenticAI_DAY_2.ipynb`  
**Case study:** Sweet Crumbs Home Bakery assistant

## What this notebook does
Practises Python foundations used in agent development (dictionaries, JSON, functions, decorators and error handling), then builds a multi-turn chatbot that retains recent conversation history.

## Concepts covered
- Using the OpenAI Python SDK with Groq's OpenAI-compatible API endpoint
- System and user message roles, temperature and token usage
- Dictionaries and safe lookups with `.get()`
- JSON serialization and parsing
- Functions, type hints and docstrings
- Decorators with `functools.wraps`
- Handling rate-limit and connection errors
- Short-term memory with a conversation history list

## How to run
1. Open the notebook in Google Colab.
2. Add a Colab Secret named `GROQ_API_KEY` and enable Notebook access.
3. Run cells in order.
4. In the final chat cell, enter messages; type `bye`, `exit` or `quit` to stop.

## Try these prompts
- `Hi, I'm Ravi. I want 2 plum cakes.`
- `What's my name?`
- `Do you deliver to my area?`

## Notes
The notebook defines a `get_price` function for Python practice; the chat loop itself calls the model directly. Tool calling is introduced on Day 4.
