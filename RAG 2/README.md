# Enhanced Scientific RAG Overhaul (PoC-497)

A modular, production-ready Proof of Concept implementing a unified retrieval pipeline for advanced scientific and research workflows. This engine leverages **LlamaIndex** and **Google Gemini** models to ingest complex academic literature and execute high-precision querying backed by strict, hallucination-free inline source attestation.

## 🚀 Core Architectural Pillars

* **Unified Metadata Layer:** Standardizes disparate input targets (e.g., Semantic Scholar API structures vs. raw text data from unstructured PDF files) with unique tracking markers.
* **Logical Text Parsing:** Protects scientific narrative logic through sentence-aware structural chunking to prevent mathematical equations or context breaks across node fragments.
* **Deterministic Attestation Engine:** Utilizes a restricted `CitationQueryEngine` to guarantee that all generated AI claims are explicitly bound to source data blocks, emitting clean source citations (`[1]`, `[2]`) alongside verification metrics.

---

## 📂 Repository Layout

```text
scientific-rag-poc/
├── data/                   # Target ingestion folder (Drop your research PDFs here)
├── src/                    # Pipeline modular codebase
│   ├── __init__.py         # Package constructor
│   ├── engine.py           # Vector space assembly and Gemini query engine configuration
│   └── ingestion.py        # PDF extraction and structural node-chunking layer
├── .env                    # System runtime keys (Ignored by Git)
├── .gitignore              # Dependency/Credential lock patterns
├── app.py                  # Operational pipeline gateway and test suite execution
└── README.md               # Pipeline documentation