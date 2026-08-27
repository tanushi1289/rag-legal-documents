# Extracting Information from Legal Documents Using RAG

A Retrieval-Augmented Generation system over a corpus of legal agreements — NDAs, confidentiality agreements, and related contracts — for question-answering and clause-level information extraction.

## Objective

Transform a collection of raw legal text files into a clean, structured, analysable corpus, then build a RAG system on top of it for information retrieval, question-answering, and knowledge extraction over legal agreements.

The work spans:

- **Understanding the corpus** — structure, content, and context of the cleaned dataset
- **Exploratory analysis** — bivariate and multivariate analysis to surface relationships and trends
- **Visualisation** — charts that make the findings interpretable
- **Insights and conclusions** — actionable conclusions drawn from the analysis
- **Documentation** — data attributes and processing steps recorded for reproducibility

## Business value

| Objective | Payoff |
|---|---|
| **Faster legal research** | Cut the time lawyers and compliance officers spend searching case law, precedents, statutes, and contract clauses |
| **Improved contract analysis** | Automatically extract key terms, obligations, and risks from lengthy contracts |
| **Regulatory compliance monitoring** | Keep businesses current with legal and regulatory changes |
| **Enhanced decision-making** | Provide context-aware legal insight for risk assessment and legal strategy |

Downstream use cases: legal chatbots, contract review automation, compliance tracking, case law analysis, and due diligence.

## Data

Legal documents and contracts as `.txt` files in a `corpus/` folder, split across four subfolders by document type — including `contractnli` (non-disclosure and confidentiality agreements).

The corpus is not committed to this repository. Place the source `.txt` files in a `corpus/` folder before running the notebook.

## Approach

1. **Data loading and preparation** — read the corpus, clean and normalise the text, structure it for indexing
2. **Exploratory analysis** — document-level and corpus-level analysis with supporting visualisations
3. **Chunking and embedding** — split documents into retrievable units and embed them
4. **Retrieval and generation** — semantic search over the index, with retrieved clauses injected into the generation prompt
5. **Evaluation** — assess retrieval and answer quality on legal queries

## Repository contents

| File | Description |
|---|---|
| `RAG_Assg_Legal_Documents_Starter.ipynb` | Complete implementation — 90 cells, all executed with outputs |

## Stack

Python · LangChain · vector search / embeddings · pandas · Matplotlib · Seaborn

## Note

Any API keys or model credentials must be supplied via environment variables — none are committed to this repository.

## Viewing the notebook

If GitHub's inline preview fails to load, use either of these — both render the fully executed notebook with all outputs:

- [Open in nbviewer](https://nbviewer.org/github/tanushi1289/rag-legal-documents/blob/main/RAG_Assg_Legal_Documents_Starter.ipynb)
- [Open in Google Colab](https://colab.research.google.com/github/tanushi1289/rag-legal-documents/blob/main/RAG_Assg_Legal_Documents_Starter.ipynb)

## Author

Tanushi Tandon — upGrad RAG assignment
