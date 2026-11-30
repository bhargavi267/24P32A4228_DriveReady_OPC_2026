# Agentic AI – Day 4: Tool-Calling Agent with Google Sheets

**Notebook:** `agenticAI_DAY4.ipynb`  
**Case study:** Sweet Crumbs Home Bakery order agent

## What this notebook does
Builds an agent that decides when to call tools. It can check menu prices, check opening hours, and save confirmed orders to a Google Sheet.

## Concepts covered
- Defining tools with the `@tool` decorator
- Pydantic schemas and input validation
- Creating an agent with `create_agent(model, tools, system_prompt)`
- Conversation history as agent memory
- Inspecting message/tool traces with `pretty_print()`
- Writing to Google Sheets with `gspread` and Colab authentication

## How to run
1. Open the notebook in Google Colab.
2. Add a Colab Secret named `GROQ_API_KEY` and enable Notebook access.
3. Run the first cell and approve Google authentication so the notebook can create a spreadsheet.
4. Run the remaining cells in order.
5. Open the printed Google Sheet link to verify saved orders.

## Notes
The first cell creates a new spreadsheet named `Sweet Crumbs Orders` each time it is run. To reuse an existing sheet, change `gc.create(...)` to `gc.open(...)` and avoid appending the header row again. Clear notebook outputs before publishing.
