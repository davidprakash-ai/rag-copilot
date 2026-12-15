# Hydraulic Systems RAG Copilot (MVP)

An intelligent copilot that answers real-world maintenance and troubleshooting questions for hydraulic systems. It combines hybrid semantic search, sensor data and a small open-source LLM, and every answer cites the manual chapter it came from.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1VGqDtpUELkvHequYR9rWzvKWpaVIi7RU)

- Project page: https://sites.google.com/view/davidprakash/home/rag-copilot
- Demo video: https://www.youtube.com/watch?v=w80iwY_Lt70
- Related: [Agentic RAG Copilot](LINK_TO_AGENTIC_REPO)

## What it does
Operators ask questions such as fault diagnosis or maintenance procedures. The copilot retrieves evidence from the manual, rig sensor readings and maintenance logs, then generates a precise, chapter-cited answer.

## Data sources
- U.S. Navy fluid power manual
- Rig sensor readings [simulated data]
- Maintenance logs [simulated data]

No employer or client data is used.

## How it works
**Hybrid retrieval pipeline**
- **Dense embeddings:** Qwen3-0.6B for semantic search
- **Keyword search:** BM25
- **Query expansion:** SPLADE
- **Reranking:** Cross-Encoder to reorder the merged candidates

**Generation**
- A DeepSeek-Qwen 1.5B model writes the answer from the retrieved context and cites the relevant chapters.

**Adaptive weighting**
- Retrieval weights adjust to the question type: troubleshooting, maintenance, or mixed sensor-plus-procedural queries.

High-level flow and sequence diagrams are on the project page.

## Design choices
- Small open-source models (0.6B embedder, 1.5B generator) keep the demo fast and runnable on free Colab compute with no API keys.
- Hybrid retrieval (dense + BM25 + SPLADE, then reranking) covers both exact terms such as part names and fault codes and semantic matches.
- Chapter citations make answers traceable to the source manual.

## How to run
Click the Colab badge, then Runtime > Run all. Dependencies are installed in the first cell. [Confirm: GPU or CPU, and approximate run time.]

## Status and limitations
This is an MVP, not a production system. Before production it would need:
- Formal evaluation of retrieval quality and answer groundedness
- Permissioning and access control on documents and sensor data
- Monitoring, logging and failure handling
- Integration with live rig data feeds

## Author
B David Prakash | https://sites.google.com/view/davidprakash
