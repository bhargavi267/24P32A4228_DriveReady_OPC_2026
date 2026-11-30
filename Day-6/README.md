# Agentic AI – Day 6: Workflows and LangGraph Chatbot with Tools

**Notebook:** `agenticAI_DAY6.ipynb`

## What this notebook does
Builds a LangGraph chatbot. The Groq LLM decides whether to answer directly or call a Wikipedia tool, then uses the tool result to write its final answer.

## Concepts covered
- LangGraph state with a `TypedDict` and `add_messages` reducer
- Graph nodes for the chatbot and tools
- Conditional edges and a tool-call loop
- Binding tools to a model with `llm.bind_tools(...)`
- Wikipedia lookup with `WikipediaQueryRun`
- Graph visualization and streaming events

## How to run
1. Open the notebook in Google Colab.
2. Add a Colab Secret named `GROQ_API_KEY` and enable Notebook access.
3. Run all cells in order.

## Notes
The graph is compiled without a checkpointer. Each separate `graph.stream(...)` call starts a fresh conversation, so the chatbot does not retain the name from a previous call.
