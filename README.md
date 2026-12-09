# 🐥 DocChat: Multi-Agent RAG System with Self-Correction

DocChat is an intelligent, verification-driven **Multi-Agent Retrieval-Augmented Generation (RAG)** application designed to extract precise, fact-checked, and hallucination-free insights from long, complex documents containing dense text, tables, and structured figures.

Built with **LangGraph**, **Docling**, **IBM watsonx.ai**, and **Gradio**, DocChat goes beyond traditional single-LLM chatbots by implementing an autonomous research, verification, and self-correction workflow.

---

## ✨ Key Features
* **📄 Advanced Document Parsing (Docling):** Accurately parses and structures complex documents (`.pdf`, `.docx`, `.txt`, `.md`), preserving tables, footnotes, and layout context.
* **🔍 Hybrid Retrieval Engine:** Combines **BM25 keyword search** and **ChromaDB vector embeddings** to retrieve the most contextually and lexically relevant passages across single or multiple files.
* **🤖 Multi-Agent Orchestration (LangGraph):**
  * **Research Agent:** Analyzes retrieved context and synthesizes an initial draft answer.
  * **Verification Agent:** Cross-checks every claim in the draft response against the original source chunks to detect hallucinations, unsupported statements, or contradictions.
  * **Self-Correction Loop:** Automatically triggers re-research and regeneration if the verification step flags inaccuracies or missing evidence.
* **🚫 Out-of-Scope Detection:** Alerts users when a query cannot be confidently answered using the uploaded documents.
* **🖥️ Interactive Gradio UI:** Clean, user-friendly interface supporting multi-file uploads, pre-loaded document examples, and side-by-side answer and verification reporting.

---

## 🏗️ System Architecture
```text
[User Query + Documents]
          │
          ▼
┌───────────────────┐
│ Document Processor │  ──► Parses & chunks files using Docling
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│ Hybrid Retriever  │  ──► Combines BM25 + Vector Search
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│  Research Agent   │  ──► Generates initial grounded response
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│Verification Agent │  ──► Fact-checks against source passages
└─────────┬─────────┘
          │
     ┌────┴────┐
  [Valid]   [Contradiction / Unsupported]
     │         │
     ▼         └──► Self-Correction Loop (Re-runs Research)
[Final Verified Answer + Report]
```

---

## 📂 Project Structure
```text
DocChat-Multi-Agent-RAG/
├── agents/                  # LangGraph workflow, Research & Verification agents
├── config/                  # Application constants and model configurations
├── document_processor/      # Docling parsing and chunking pipeline
├── examples/                # Sample documents and preset queries
├── retriever/               # Hybrid retriever (BM25 + Vector Store)
├── utils/                   # Logging and helper utilities
├── app.py                   # Main Gradio web application entry point
├── requirements.txt         # Project dependencies
└── README.md                # Project documentation
```

---

## 🚀 Getting Started
### Prerequisites
* Python 3.11+
* IBM watsonx.ai credentials (API Key & Project ID) configured in your environment variables if running outside the IBM Skills Network Lab environment.

### Installation
1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd DocChat-Multi-Agent-RAG
   ```
2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
4. **Run the application:**
   ```bash
   python app.py
   ```
5. **Open the Web UI:**
   Navigate to `http://127.0.0.1:5000` in your browser.

---

## 🛠️ Tech Stack
* **Orchestration:** LangGraph, LangChain
* **LLM & Embeddings:** IBM watsonx.ai (Granite / Llama models)
* **Document Processing:** Docling
* **Retrieval:** Rank-BM25, ChromaDB
* **Frontend:** Gradio

---

## 🙏 Acknowledgments
Developed as part of the **IBM Skills Network** hands-on lab: *Agentic AI: LangChain and LangGraph*.
