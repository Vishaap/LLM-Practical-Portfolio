# Lab 5 - Retrieval-Augmented Generation: Hybrid Retrieval and Reranking

**Practical:** University document assistant using Retrieval-Augmented Generation  
**Group activity:** Group 1 - Hybrid Retrieval and Reranking  
**Primary practical record:** [Main executed notebook](notebooks/Lab_05_Hybrid_RAG_University_Assistant_FINAL.ipynb)

## Scope

This section details the implementation and analysis undertaken for a university based document knowledge assistance system. Only the `computing_award_handbook.pdf` file has been used as the knowledge source for both retrieval experiments and analysis results within this notebook. From this file 39 text sections were created and added to a ChromaDB database.

Group 1 extended functionality includes BM25 keyword based, vector similarity based and combined (Reciprocal Rank Fusion) retrieval methods. CrossEncoder re-ranking is also supported. The notebook contains all of the code, analysis and results (along with analysis interpretations) relating to this work. This README file describes the background to, and details of, the project along with guidance on how to reproduce it.

Whilst the Streamlit application allows multiple PDFs to be uploaded (for testing purposes - separately to the handbook-only analysis), the notebook analysis only relates to the `computing_award_handbook.pdf`.

## Project implementation

The project comprises several sub-components:

| Component | Purpose |
|---|---|
| `app.py` |  Enables PDF uploads, selection of retrieval type(s), question input and viewing of referenced documents. |
| `ingest.py` |  Handles checking, processing (text extraction and sectioning) of uploaded PDFs and adding to ChromaDB along with associated document information. |
| `rag_pipeline.py` |  Used to generate answers from retrieved information. Includes the prompt for generating answer responses based on retrieved information. |
| `hybrid_retrieval.py` |  Implements the 5 different retrieval types. Also includes BM25 processing and both Reciprocal Rank Fusion and CrossEncoder re-ranking functionality. |
| `notebooks/Lab_05_Hybrid_RAG_University_Assistant_FINAL.ipynb` | Individual practical notebook, with code, outputs and detailed evaluation. |
| `notebooks/archive/` | Older notebook (used for initial analysis) - kept as part of project development history to support analysis undertaken as part of Year 4 table extraction analysis. |
| `resources/computing_award_handbook.pdf` |  PDF used as knowledge source for notebook analysis. |
| `evaluation/` | Contains the analysis questions along with analysis results for each question. Also includes outputs from comparing generated answers. |
| `screenshots/` |  Diagrams and images showing system design, analysis results and Streamlit application. |

## System architecture

Text is extracted from uploaded PDFs. Text sections are then split (overlapping sections) and added to a ChromaDB database. Both vector similarity and BM25 keyword based retrieval methods are then used to retrieve ordered lists of potential document sections. Hybrid retrieval methods combine these lists (using Reciprocal Rank Fusion). An optional further step utilises CrossEncoder to re-order the retrieved document sections prior to generating answers.

![Hybrid RAG architecture](screenshots/hybrid_rag_architecture.png)

Five retrieval types have been implemented- `vector`, `vector_rerank`, `bm25`, `hybrid` and `hybrid_rerank`. The vector only retrieval type provides the pure vector similarity analysis. The common base retrieval type is `vector_rerank`. Group 1 extended functionality (`hybrid_rerank`) was used to compare directly the proposed and base retrieval types.

## Experimental findings

All analysis questions are detailed within the notebook along with expert defined ‘relevant’ indicators. Results for each question are analysed and visualised. Overall, this analysis did not show improved retrieval performance using the hybrid re-ranked approach (on this limited test data set). Again, using table-based Computer Science questions highlights areas where even the top 5 retrieved sections can fail to meet requirements. As noted above, detailed analysis results are held within the notebook and evaluation files - they are not re-produced here.

Within the notebook (Section 14.4) the approach for comparing generated answers using both `vector_rerank` and `hybrid_rerank` retrieval types is defined. Twelve analysable questions were analysed in this manner. Currently within the given folder is CSV file containing analysis results for these questions.

## Streamlit application

Multiple PDFs can be uploaded via the Streamlit application. Each uploaded PDF is processed using the ingest functionality. All 5 retrieval options are supported. For each retrieved section, the Streamlit application shows the name and page number of the relevant document. Thus, the application does meet Lab Sheet 5 requirements for handling multiple PDFs.

Two screenshots of the Streamlit application are currently provided. Both show the retrieval options and an example answer. However, both also show **No PDFs stored yet** in the section listing stored documents. Hence they do not confirm that any PDFs have been processed (and/or that multiple PDFs were successfully indexed) - a separate screenshot (or series of screenshots) of a running instance of the application should show that at least two PDFs have been processed. Such screenshots are still to be obtained.

As noted above, the Streamlit application analysis is separate from notebook analysis. Uploading either the assessment instructions and/or Lab Sheet 5 does not alter the data and analysis results for the handbook-only analysis.

## Environment and reproduction

Project package dependencies are listed in `requirements.txt`. Locally, Ollama is used to host both the embedding (`qwen3-embedding:0.6b`) and answer generation (`llama3.2:3b`) models. The CrossEncoder model (`cross-encoder/ms-marco-MiniLM-L-6-v2`) is accessed via Sentence Transformers when first using CrossEncoder for re-ranking.

At the project level, the environment and packages can be set up using:

```powershell
py -3.12 -m venv rag_env
.\rag_env\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m pip install ipykernel
```

The Ollama models are available through:

```powershell
ollama pull llama3.2:3b
ollama pull qwen3-embedding:0.6b
ollama list
```

The notebook is in the `notebooks/` directory. It identifies the project level by searching for the `resources/` directory. On a new execution, fresh `data` and `chroma_db` directories are created. The handbook is then re-ingested into the project directory (and appears in the list of stored documents). The Streamlit application is started from the project level using:

```powershell
streamlit run app.py
```

Both `data/` (for storing uploaded PDFs) and `chroma_db/` (for storing the vector database) directories are dynamically created by the Streamlit application. As discussed above, these directories are not included in the standardised portfolio as they contain machine specific (but re-producible) information. The original handbook remains in the `resources/` directory.

## Code provenance

As described in Lab Sheet 5, the project used provided information detailing both the Lab Sheet 5 task and basic Retrieval-Augmented Generation approach. Initial application code (`app.py, ingest.py and rag_pipeline.py`) was also provided as the starting point for Lab 5. Further, Group 1 extended functionality (`hybrid_retrieval.py` including BM25 processing, Reciprocal Rank Fusion and CrossEncoder re-ranking) was provided as the common group Lab 5 extended implementation. 

## References

- PUSL3205 Large Language Models and Generative AI, Lab Sheet 5.
- PUSL3205 Large Language Models and Generative AI, Enhanced Practical Assessment Brief 2026-27, especially the practical portfolio requirements and marking rubric.
- [LangChain Ollama integration](https://reference.langchain.com/python/langchain-ollama)
- [LangChain Chroma integration](https://reference.langchain.com/python/langchain-chroma)
- [rank-bm25](https://github.com/dorianbrown/rank_bm25)
- [Sentence Transformers CrossEncoder](https://www.sbert.net/docs/cross_encoder/usage/usage.html)
- [Streamlit documentation](https://docs.streamlit.io/)
