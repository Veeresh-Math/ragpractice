<!--
  PDF COPILOT / RAGPRACTICE — AURORA GLASS PROJECT README
  ───────────────────────────────────────────────────────
  Dark:  #0b1220 panel · #f5f7ff text · mint #63e6be · green #30d158
  Light: #f7f9fc page · #141a24 text · mint #0f766e
  Rhythm: hero → badges → what → workspaces → flow → stack → quickstart →
          structure → notes.
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img alt="PDF Copilot — chat with any PDF, extract structured insights, and save tagged notes" src="./assets/hero.svg" width="100%">
</picture>

<br/>

<div align="center">

[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![LangChain](https://img.shields.io/badge/LangChain-0.1%2B-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)](https://www.langchain.com/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com/)
[![FAISS](https://img.shields.io/badge/FAISS-vector%20search-63e6be?style=for-the-badge)](https://github.com/facebookresearch/faiss)
[![pdfplumber](https://img.shields.io/badge/pdfplumber-PDF%20parsing-30d158?style=for-the-badge)](https://github.com/jsvine/pdfplumber)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)

</div>

<br/>

> **PDF Copilot** turns any uploaded PDF into a working knowledge base: ask grounded questions in a chat, extract a slide-ready structured brief, and save the best findings as **searchable, tagged notes**.

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ workspaces`

| Tab | What you get |
|---|---|
| **💬 Q&A Chat** | Retrieval-augmented answers grounded in the uploaded PDF (FAISS top-4 retrieval). Save any question + answer as a note with tags. |
| **📑 Structured Insights** | One click produces **Title**, **Executive Summary**, **Key Trends**, **Tools & Features Mentioned**, and **Slide-Ready Bullet Points** — each section individually saveable. |
| **🏷️ Saved Notes** | Search notes by content, filter by tag, view timestamps, and delete — your personal insight inbox for the session. |

Every note accepts `#hashtags` and comma-separated tags, so research from multiple PDFs stays organised.

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ how-it-works`

```mermaid
flowchart LR
    A["📄 Upload PDF"] --> B["pdfplumber<br/>text extraction"]
    B --> C["RecursiveCharacterTextSplitter<br/>chunk 1000 · overlap 200"]
    C --> D["OpenAIEmbeddings"]
    D --> E[("FAISS<br/>vector store")]

    E --> F["RetrievalQA<br/>top k = 4"]
    F --> G["💬 Grounded answer"]

    B --> H["LLMChain<br/>structured prompt"]
    H --> I["📑 Title · Summary · Trends · Tools · Bullets"]

    G --> J["🏷️ Save as tagged note"]
    I --> J
    J --> K["Search by text or tag"]
```

### Engineering details

- **Better parsing** — `pdfplumber` instead of `PyPDF2` handles multi-column and layout-heavy PDFs.
- **Context-preserving chunks** — 1,000-character chunks with 200-character overlap and paragraph-aware separators.
- **Graceful fallback** — if `LLMChain` is unavailable in the installed LangChain version, a direct OpenAI API call (`gpt-3.5-turbo`) produces the same structured sections.
- **Session-scoped state** — notes, vector store, and raw text live in `st.session_state`; nothing is uploaded anywhere except the OpenAI API.

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ stack`

| Layer | Technology | Role |
|---|---|---|
| UI | Streamlit | 3-tab app + sidebar upload |
| PDF parsing | pdfplumber | Layout-aware text extraction |
| Chunking | LangChain `RecursiveCharacterTextSplitter` | Chunk 1000 / overlap 200 |
| Embeddings + LLM | OpenAI via `langchain-openai` | Vectors + answers + summaries |
| Vector store | FAISS (`faiss-cpu`) | In-memory similarity search |
| QA chain | LangChain `RetrievalQA` | Grounded answers, k=4 |
| Summarisation | `LLMChain` + fallback direct `openai` SDK | Structured brief |
| Utilities | `re`, `datetime`, `python-dateutil` | Tag parsing, timestamps |

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ quickstart`

```bash
git clone https://github.com/Veeresh-Math/ragpractice.git
cd ragpractice

pip install -r requirements.txt
```

Add your key to `.streamlit/secrets.toml` (create the folder/file if needed):

```toml
[general]
openai_api_key = "sk-..."
```

```bash
streamlit run app.py            # http://localhost:8501
```

> `.streamlit/secrets.toml` should never be committed — keep it in `.gitignore`.

<br/>

## `$ project-map`

```
ragpractice/
├── app.py              # Entire app: PDF pipeline, 3 tabs, notes engine
├── requirements.txt    # streamlit · openai · langchain · langchain-community ·
│                       # langchain-openai · pdfplumber · faiss-cpu · python-dateutil
├── assets/
│   ├── hero.svg        # Dark hero banner
│   └── hero-light.svg  # Light hero banner
├── .gitignore
└── README.md
```

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

<div align="center">

### 🧪 Try it with

A research paper · a product manual · a pitch deck export · an annual report — anything with selectable text.

<sub>Forked from <a href="https://github.com/techleadershub/ragpractice">techleadershub/ragpractice</a> and extended with structured insights, tagged notes, and pdfplumber parsing.</sub>

<sub>Designed &amp; built by <strong>Veeresh Math</strong> · 2026 · Aurora Glass system</sub>

</div>
