This is a benchmark data repository, not a code project. The primary artifact is `benchmarks.csv`.

See the root `AGENTS.md` for full AI agent instructions. Key rules:

- `benchmarks.csv` has 18 columns in a strict order — never reorder or reformat
- Append new rows at the bottom — never re-sort existing data
- Never fabricate, estimate, or interpolate benchmark numbers
- llama.cpp is the baseline engine; other engines (Ollama, vLLM, etc.) are accepted as supplementary rows — always fill the `engine` column
- Leave fields empty rather than guess
