# Tech-Practice Benchmarks — Agent Guide

This is a **data repository**, not a typical code project. The primary artifact is `benchmarks.csv` — a structured dataset of reproducible local AI inference benchmarks from the [Tech-Practice](https://www.youtube.com/@tech-practice9805) YouTube channel.

## Repository Structure

```
benchmarks.csv          ← The dataset. This is the source of truth.
index.html              ← Static visualization page (standalone, no build step)
README.md               ← Human-facing documentation
CONTRIBUTING.md         ← How to run benchmarks and submit results
.github/ISSUE_TEMPLATE/ ← GitHub form for benchmark submissions
```

## CSV Schema (column order matters)

The CSV has exactly 18 columns in this order:

```
device, vram_gb, os, engine, engine_version, model, quantization,
prompt_tokens, generation_tokens, prompt_eval_tps, generation_tps,
batch_size, n_gpu_layers, flash_attention, power_draw_w, date_tested,
video_url, notes
```

- Every row must have exactly 18 comma-separated fields (use empty fields for missing data, never omit columns)
- `engine` identifies the inference engine: `llama.cpp` (baseline), `ollama`, `vllm`, `exllamav2`, `lm-studio`, `mlx`, etc.
- `quantization` uses llama.cpp naming: `Q4_0`, `Q4_K_S`, `Q4_K_M`, `Q5_0`, `Q5_K_S`, `Q5_K_M`, `Q6_K`, `Q8_0`, `F16` (other engines may use their own naming — record as-is)
- `flash_attention` is `yes`, `no`, or empty
- `date_tested` format is `YYYY-MM-DD`
- Numeric fields (`vram_gb`, `prompt_tokens`, etc.) are plain integers — no units, no commas, no quotes

## Rules for AI Agents

### Reading / Analyzing

- Parse `benchmarks.csv` directly — it is valid RFC 4180 CSV with a header row
- When comparing devices, note that results vary by model/quantization/context — always qualify comparisons
- Source videos are linked per row; cite them when referencing specific results
- The `notes` column contains important context (e.g., "live chat" vs "llama-bench" methodology)

### Contributing / Modifying

- **Append only** — add new rows at the end of `benchmarks.csv`, never reorder or re-sort
- **Never modify existing data rows** unless correcting a verified error (with explanation in PR)
- **Never fabricate, interpolate, or estimate benchmark numbers** — every value must come from actual benchmark output
- **Leave fields empty rather than guess** — an empty field is better than a wrong one
- **Do not reformat the CSV** — no quoting changes, no whitespace normalization, no column reordering
- **Do not touch `index.html`** unless specifically asked — it is a standalone file with no build system
- Commit messages should follow the pattern: `Add benchmark: {device} — {model} ({quantization})`

### Multi-Engine Policy

- **llama.cpp is the baseline.** Every device should have llama.cpp results as the reference point for apples-to-apples comparison.
- Other engines (Ollama, vLLM, ExLlamaV2, LM Studio, MLX, etc.) are welcome as **supplementary rows**.
- When comparing hardware, default to llama.cpp rows unless the user explicitly requests cross-engine comparison.
- When comparing engines, control for device + model + quantization.
- The `engine` column is the filter key — always include it in queries and comparisons.

### Submitting on Behalf of Users

If a user asks you to submit their benchmark results:

1. Validate that they provide at minimum: device, vram_gb, os, engine, model, quantization, prompt_eval_tps or generation_tps, and raw terminal output
2. Prefer opening a GitHub issue using the `submit-benchmark.yml` template over a direct PR — this lets maintainers verify
3. Never submit results without raw terminal output from the benchmark tool as evidence

## What This Repo Is NOT

- Not a code library — there are no dependencies, no package manager, no build step
- Not a benchmark runner — it stores results, it doesn't execute benchmarks
- Not a general LLM leaderboard — it tracks local consumer hardware performance across inference engines, with llama.cpp as the baseline
