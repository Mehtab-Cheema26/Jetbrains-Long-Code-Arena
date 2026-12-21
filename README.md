# JetBrains Long Code Arena — Repository-Scale LLM Evaluation

**Co-author · CODEX Vol. 2, No. 1 (2026)**  
University of Toronto Mississauga · CSC393 (Fall 2025)

📄 **Paper:** [CODEX Vol. 2 (2026)](https://jps.library.utoronto.ca/index.php/mcsjournal/issue/view/vol2)  
🔗 **Full Team Repository:** [CSC392-CSC492-Building-AI-ML-systems/Autumn2025-JetBrains-LongCodeArena](https://github.com/CSC392-CSC492-Building-AI-ML-systems/Autumn2025-JetBrains-LongCodeArena)

## Overview

Repository-level LLM benchmarking extends isolated code evaluation to full project context. This project extends **3 upstream JetBrains Long Code Arena benchmarks**:

- Project-level next-line code completion
- Library-based code generation
- Module summarization

## Highlights

- **Models Benchmarked:** Compared 7 LLMs across API and open-weight families (GPT-3.5, GPT-4.1-Nano/Mini, GPT-5-Nano/Mini, DeepSeek-V3.1, Qwen3-Coder-480B) using OpenAI, Together AI, and Hugging Face inference.
- **Prompting Result:** Improved GPT-5 Nano module-summary CompScore from **70.28% to 77.91%** (+7.63 pp / +10.9% relative) across 7 structured prompt variants.
- **Retrieval & Preprocessing:** Compared BM25 relevance ranking against path-distance and zero-context baselines across candidate budgets (20/50/200), and implemented AST-based context cleaning.
- **Evaluation Metrics:** Implemented all 4 **CodeBLEU** components (n-gram, weighted n-gram, syntax, dataflow match), plus **BERTScore** and LLM-as-judge **CompScore**.

## Tech Stack

`Python` · `OpenAI API` · `Together AI` · `Hugging Face` · `BM25` · `AST` · `CodeBLEU` · `BERTScore`
```[cite: 1]
