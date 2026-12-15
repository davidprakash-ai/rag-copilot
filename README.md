# Hydraulic Systems RAG Copilot (MVP)

A retrieval-augmented copilot that answers hydraulic-rig maintenance and troubleshooting questions from a technical manual, rig sensor readings and maintenance logs, citing the manual chapter each answer comes from.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/davidprakash-ai/rag-copilot/blob/main/HYDRAULIC_RIG_RAG_COPILOT.ipynb)

- Project page: https://sites.google.com/view/davidprakash/home/rag-copilot
- Demo video: https://www.youtube.com/watch?v=w80iwY_Lt70
- Related: [Agentic RAG Copilot](https://github.com/davidprakash-ai/agentic-rag-copilot)

## Data (be aware: mostly synthetic)
- **Manual:** the public U.S. Navy Fluid Power manual, downloaded at run time, split into chapters.
- **Sensor readings:** synthetic. 500 hourly samples from seeded Gaussians (seed 42), with faults injected at fixed points (cooler degradation, pump leakage, a vibration spike).
- **Maintenance logs:** generated from templates over the synthetic sensor data.
- **Alarm thresholds:** a short hand-written knowledge base.

No employer or client data is used.

## Pipeline
- **Chunking:** semantic chunks of ~500 characters with 100 overlap.
- **Retrieval:** Qwen3-Embedding-0.6B dense vectors in ChromaDB, combined with BM25 (0.6 vector / 0.4 keyword), SPLADE v3 query expansion, a MiniLM cross-encoder reranker and diversity re-ranking. Chapter and query-type affinity boosts adapt retrieval to troubleshooting, maintenance and mixed sensor-plus-procedure questions.
- **Generation:** DeepSeek-R1-Distill-Qwen-1.5B (deterministic beam search), with chapter citations. The top 5 retrieved chunks are passed to the model.

## Evaluation (6 questions, heuristic)
The built-in diagnostic scores each answer on expected-keyword coverage, expected-chapter citation and (for mixed questions) presence of the live sensor values. The composite weights chapter citation 60% and keywords 40%, or 40/40/20 including sensor values for mixed questions. It checks citation and terminology, not factual correctness.

Saved run on a Tesla T4: average composite **6.2/10**, with per-question scores of 8.3, 8.3, 8.9, 1.3, 4.7 and 6.0. Latency was roughly 14 to 31 s per question.

## Known limitations
- **Sensor values did not appear in any answer** in the saved run (0% sensor integration, including the question that asks for the current pressure reading). Sensor-aware answering is not working yet.
- One question (vibration risks) cited no chapter and scored 1.3.
- The six test questions and their expected keywords and chapters were hand-written, and the metric rewards citation and wording over correctness. ROUGE-L and BERTScore against short reference answers were near zero and are not used in the composite.
- Synthetic sensor data, so results say nothing about a real rig.

## Before production
Fix sensor grounding, evaluate against a larger held-out set with human or stronger-model grading, add access control, tracing and failure handling, and connect a real sensor feed.

## Run
Open in Colab with a T4 GPU and choose Runtime > Run all. The first cell installs dependencies. No API keys are needed.

## Author
B David Prakash | https://sites.google.com/view/davidprakash
