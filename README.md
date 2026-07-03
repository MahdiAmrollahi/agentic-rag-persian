# 🧠 Agentic RAG — Persian PhD Admissions Assistant

A lightweight **agentic Retrieval-Augmented Generation (RAG)** system built from scratch in a single Jupyter Notebook. It reasons over a Persian-language PhD admissions PDF using a **ReAct agent loop** that dynamically picks the right tool for the job.

> No LangChain. No CrewAI. No AutoGen. Just raw prompts, embeddings, and a clever tool router.

---

## ✨ What It Does

You ask a question in Persian → the agent figures out which tool to use → loops until it has enough evidence → returns a final answer.

```
User Query
   ↓
LLM picks a tool:  search  |  summarize  |  calculator
   ↓
Tool runs, observation is fed back
   ↓
Loop until the agent emits  final_answer
```

---

## 🛠️ The Three Tools

| Tool | Purpose |
|---|---|
| `search_tool` | Semantic retrieval over chunked PDF embeddings (multilingual MiniLM) |
| `summarize_tool` | LLM-powered summarization of long retrieved passages |
| `calculator_tool` | Safe arithmetic for score totals, percentages, multi-hop math |

---

## 🧩 Pipeline

1. **Extract** Persian text from the PDF (PyMuPDF)
2. **Chunk** with overlap (1000 / 200 chars)
3. **Embed** using `paraphrase-multilingual-MiniLM-L12-v2`
4. **Retrieve** via cosine similarity
5. **Route** with a structured JSON ReAct prompt
6. **Loop** the agent until `final_answer` is produced

---

## 🧪 What's Tested

- Factual lookups (e.g. *minimum GPA?*)
- Multi-hop reasoning (*"find research scores, then sum them"*)
- Pure arithmetic (*"15 + 8 = ?"*)
- Summarization (*"registration conditions in 3 sentences"*)
- Edge cases (*"can a low-GPA student register?"*)

---

## 🚀 Quick Start

```bash
pip install openai pymupdf sentence-transformers scikit-learn numpy pandas faiss-cpu
```

Drop your OpenRouter API key into `API_KEY`, point `PDF_PATH` at your document, and run the notebook top-to-bottom.

**Model used:** `google/gemma-4-26b-a4b-it:free` via OpenRouter.

---

## 📚 Stack

- **LLM:** OpenRouter (free tier)
- **Embeddings:** `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`
- **Retrieval:** cosine similarity over NumPy arrays
- **PDF:** PyMuPDF
- **Agent loop:** hand-rolled ReAct with strict JSON outputs

---

## ⚠️ Notes

- Designed to be **free-tier friendly** — no heavy vector DB required.
- The agent is forced to **always search first** for factual questions and to **always use `calculator()`** for math. No silent hand-waving.
- Output is validated as JSON at every step, with a tolerant parser that strips stray markdown fences.

---

## 📄 Document

The default knowledge base is the **PhD admission call & regulations (استادمحور 405)** from Iran University of Science and Technology — a dense Persian regulatory PDF perfect for stress-testing retrieval and multi-step reasoning.
