# Evaluation artefacts

The main notebook is the primary record of the evaluation design, calculations, outputs and interpretation. The CSV files provide machine-readable copies of the question set and measured results.

- `evaluation_dataset.csv` records the seven questions, reference answers, supporting handbook pages and expected details. 
- `phrase_coverage_results.csv` records the exploratory expected-phrase comparison for six answerable questions across the five retrieval modes.
- `retrieval_metrics.csv` records per-question Recall@5, MRR, retrieval latency and the retrieved page sequence for each mode.
- `retrieval_summary.csv` contains the aggregated retrieval comparison.
- `top5_page_comparison.csv` compares the ordered top-five page-number sequences for `vector_rerank` and `hybrid_rerank`.
- `answer_comparison.csv` is intended to contain the full generated responses for all six answerable questions under both `vector_rerank` and `hybrid_rerank` (12 responses in total). 
- `answer_correctness_assessment_template.csv` is generated alongside the full answer comparison and records the question, reference answer, generated answer, source pages and manual correctness judgement. 

The answer-comparison outputs are produced by Section 14.4 of the main notebook. The saved answer CSV and manual-assessment template in the supplied archive need to be regenerated after that section is executed in the local Ollama environment. The manual judgements require comparison of each generated answer with the reference answer and the supporting handbook passage; expected-phrase matching alone is not a correctness judgement.

All retrieval metrics in this folder are based on the six answerable questions and the single source document `computing_award_handbook.pdf`. The separate unavailable-information question is excluded from Recall@5 and MRR.

Latency values measure the retrieval pipeline and do not include end-to-end LLM answer-generation time.
