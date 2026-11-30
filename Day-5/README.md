# Agentic AI – Day 5: Memory and RAG (Ask Questions About a PDF)

**Notebook:** `agenticAI_DAY5.ipynb`  
**Expected sample document:** `The_Little_Lantern.pdf`

## What this notebook does
Builds a Retrieval-Augmented Generation (RAG) pipeline: extract PDF text (with OCR fallback), split it into chunks, embed the chunks, store them in a FAISS index, retrieve relevant text, and answer questions using the retrieved context.

## Concepts covered
- Sentence-transformer embeddings
- PDF text extraction with PyMuPDF and OCR fallback with Tesseract
- Chunking with overlap
- FAISS vector search using normalized embeddings
- Grounded prompting that restricts answers to the supplied document

## How to run
1. Open the notebook in Google Colab.
2. Run the installation and embedding cells.
3. When prompted, upload a PDF file. The notebook documentation refers to `The_Little_Lantern.pdf`.
4. Enter your Groq API key when prompted (the input is hidden).
5. Run the final question loop; type `exit` to stop.

## Important
`The_Little_Lantern.pdf` was referenced by the supplied README/notebook instructions but was **not present in the supplied ZIP**. Add the PDF to this folder or upload it to Colab separately before running the PDF-ingestion cell.
