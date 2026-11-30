# Agentic AI – Day 3: Prompt Templates, Chains, Memory and Testing

**Notebook:** `agenticAI_DAY_3.ipynb`  
**Test data:** `test.csv`  
**Case study:** Sweet Crumbs Home Bakery assistant

## What this notebook does
Builds a LangChain prompt-to-model-to-parser chain with chat history, then adds a small automated test runner that checks model answers against expected keywords from a CSV file.

## Concepts covered
- `ChatPromptTemplate` and `MessagesPlaceholder`
- LCEL chains: `prompt | llm | StrOutputParser()`
- Manual conversation memory
- Prompt testing with a CSV-driven pass/fail loop

## How to run
1. Open the notebook in Google Colab.
2. Add a Colab Secret named `GROQ_API_KEY` and enable Notebook access.
3. Upload `test.csv` to the Colab session, or change the path in `run_tests()`.
4. Run all cells in order.

## Notes
The checker uses simple case-insensitive substring matching. A correct answer phrased differently can therefore be marked as a failure. Model results may vary between runs.
