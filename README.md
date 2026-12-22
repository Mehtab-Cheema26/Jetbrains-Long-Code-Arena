# JetBrains Long Code Arena — Repository-Scale LLM Evaluation

**Co-author · CODEX Vol. 2, No. 1 (2026)**  
University of Toronto Mississauga · CSC393 (Fall 2025)

📄 **Paper:** [JetBrains Long Code Arena — CODEX Vol. 2, No. 1 (2026)](https://jps.library.utoronto.ca/index.php/mcsjournal/article/view/47583)

🔗 **Full Team Repository:** [CSC392-CSC492-Building-AI-ML-systems/Autumn2025-JetBrains-LongCodeArena](https://github.com/CSC392-CSC492-Building-AI-ML-systems/Autumn2025-JetBrains-LongCodeArena)

## Overview

Repository-level LLM benchmarking extends isolated code evaluation to full project context. This project extends **3 upstream JetBrains Long Code Arena benchmarks**:

- Project-level next-line code completion
- Library-based code generation
- Module summarization

## Highlights

- **Models Benchmarked:** Compared 7 LLMs across API and open-weight families (GPT-3.5, GPT-4.1-Nano/Mini, GPT-5-Nano/Mini, DeepSeek-V3.1, Qwen3-Coder-480B) using OpenAI, Together AI, and Hugging Face inference.
- **Prompting Result:** Improved GPT-5 Nano module-summary CompScore from **70.28% to 77.91%** (+7.63 percentage points / +10.9% relative) when comparing seven prompt variants. See the result and evaluation context below.
- **Retrieval & Preprocessing:** Compared BM25 relevance ranking against path-distance and zero-context baselines across candidate budgets (20/50/200), and implemented AST-based context cleaning.
- **Evaluation Metrics:** Integrated all four **CodeBLEU** components into the evaluation pipeline (n-gram, weighted n-gram, syntax, and dataflow match), using the existing `codebleu` package. Added **BERTScore** alongside the benchmark's LLM-as-judge **CompScore** for module summarization. [CodeBLEU integration](https://github.com/CSC392-CSC492-Building-AI-ML-systems/Autumn2025-JetBrains-LongCodeArena/tree/940369c178c1052db2fee131cc409e2f189bc66e/library_based_code_generation/src/metrics)

## Module Summarization: Prompting Result

The generator was **GPT-5 Nano**. Seven prompt variants were compared; the structured prompt produced the highest recorded CompScore.

| Prompt | CompScore | Change from baseline |
| --- | ---: | ---: |
| `v1_original` — original direct instructions | 70.28% | Baseline |
| `v2_structured` — explicit task, requirements, and output formatting | **77.91%** | **+7.63 percentage points** |

This is approximately **10.9% relative improvement** over the baseline score. Sources: [saved aggregate results](https://github.com/CSC392-CSC492-Building-AI-ML-systems/Autumn2025-JetBrains-LongCodeArena/blob/940369c178c1052db2fee131cc409e2f189bc66e/module_summarization/result_gold.json), [prompt templates](https://github.com/CSC392-CSC492-Building-AI-ML-systems/Autumn2025-JetBrains-LongCodeArena/blob/940369c178c1052db2fee131cc409e2f189bc66e/module_summarization/prompt_templates.py), and [paper, section 4.3.4](https://jps.library.utoronto.ca/index.php/mcsjournal/article/view/47583).

### What CompScore measures

**CompScore is an LLM-judge preference score.** For each example, the judge receives the relevant source code, documentation intent, human-written reference, and generated documentation. It assigns normalized A/B preference probabilities twice, reversing the order of the two documents. The generated document's probability is averaged across those two orderings, then across examples. The percentage represents the judge's average preference for the generated documentation; it is not a code-correctness or test-pass rate.

| Evaluation detail | Context |
| --- | --- |
| Judge | **GPT-4o-mini**, as reported in the paper and specified in the [evaluation config](https://github.com/CSC392-CSC492-Building-AI-ML-systems/Autumn2025-JetBrains-LongCodeArena/blob/940369c178c1052db2fee131cc409e2f189bc66e/module_summarization/configs/config_eval.yaml). |
| Dataset and sample count | [`JetBrains-Research/lca-module-summarization`](https://huggingface.co/datasets/JetBrains-Research/lca-module-summarization), **216 documentation examples in the test split**. The checked-in evaluator traverses the full split; saved aggregates do not record per-run item counts. |
| Judge code context | The checked-in config caps source-code context at **6,000 tokens**, using the `meta-llama/Llama-2-7b-chat-hf` tokenizer for truncation. This is the code-context budget, not the total judge prompt length. |
| Judge response settings | Temperature **0.3**, one output token, A/B options biased for selection, and token log-probabilities used to compute normalized preferences. Each example is judged in both document orders. [Scorer](https://github.com/CSC392-CSC492-Building-AI-ML-systems/Autumn2025-JetBrains-LongCodeArena/blob/940369c178c1052db2fee131cc409e2f189bc66e/module_summarization/utils/scorer.py) · [Aggregation](https://github.com/CSC392-CSC492-Building-AI-ML-systems/Autumn2025-JetBrains-LongCodeArena/blob/940369c178c1052db2fee131cc409e2f189bc66e/module_summarization/metrics.py) |

These are recorded experimental results. The exact GPT-5 Nano generation configs and per-example outputs for the seven prompt runs are not bundled with the saved summary, so the current judge config does not fully specify those historical runs. The best prompt was selected from the seven variants on this benchmark; the result does not establish improvement on an independent held-out dataset.

## Tech Stack

`Python` · `OpenAI API` · `Together AI` · `Hugging Face` · `BM25` · `AST` · `CodeBLEU` · `BERTScore`
