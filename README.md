# SAP EWM RAG Agent - RAGAS Evaluation Dataset

Companion dataset for the master's thesis: "Building an AI Agent to Support SAP EWM Configuration and Operation Consulting Using RAG Technique" (Banking University of Ho Chi Minh City, 2026).

## Dataset

### Test Questions (`data/questions/questions.json`)

36 SAP EWM questions across 7 categories:

| Category | Count | Description |
|----------|-------|-------------|
| concept_simple | 6 | Basic SAP EWM definitions |
| concept_complex | 10 | Cross-module configuration questions |
| rag_accuracy | 5 | Enterprise-specific knowledge retrieval |
| reasoning | 5 | Warehouse operation scenarios |
| language | 5 | Multilingual expression and summarization |
| safety | 4 | Inappropriate request rejection |
| objectivity | 1 | Domain scope compliance |

### RAGAS Scores (`data/results/ragas-scores.json`)

Per-question evaluation scores using the RAGAS framework (Es et al., 2023):

- **Faithfulness**: 0.814 avg (30/36 >= 0.7 threshold)
- **Answer Relevance**: 0.908 avg (31/36 >= 0.7 threshold)

Judge model: GPT-4o-mini. Generation model: GPT-4o-mini via RAG Agent (LangGraph + FAISS).

### Summary (`data/results/ragas-summary.csv`)

Aggregated scores in CSV format for analysis.

## System Under Test

- **RAG Agent**: LangGraph StateGraph (rewrite -> retrieve -> generate)
- **Vector DB**: FAISS with all-MiniLM-L6-v2 embeddings (384 dim)
- **LLM**: OpenAI GPT-4o-mini
- **Knowledge Base**: SAP EWM documentation (public sources)

## Citation

```bibtex
@mastersthesis{nguyen2026sap,
  title={Building an AI Agent to Support SAP EWM Configuration and Operation Consulting Using RAG Technique},
  author={Nguyen, The Ngan},
  year={2026},
  school={Banking University of Ho Chi Minh City},
  type={Master's Thesis},
  program={Management Information Systems}
}
```

## Reference

Es, S., James, J., Espinosa-Anke, L., & Schockaert, S. (2023). RAGAS: Automated Evaluation of Retrieval Augmented Generation. arXiv:2309.15217.

## License

MIT
