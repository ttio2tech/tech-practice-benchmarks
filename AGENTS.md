# AI Agent Instructions

This file provides context for AI agents working with this repository.
See also: [CLAUDE.md](CLAUDE.md) for Claude-specific guidance.

## What This Repo Is

A structured dataset of reproducible local AI inference benchmarks tested on consumer GPUs and Apple Silicon. The primary artifact is `benchmarks.csv`. The baseline engine is llama.cpp; results from other engines (Ollama, vLLM, ExLlamaV2, LM Studio, MLX, etc.) are accepted as supplementary data.

Data comes from the [Tech-Practice](https://www.youtube.com/@tech-practice9805) YouTube channel. Community contributions are accepted via GitHub Issues or Pull Requests.

## Key Files

| File | Purpose | Editable? |
|---|---|---|
| `benchmarks.csv` | The dataset — source of truth | Append-only |
| `README.md` | Documentation for humans | Yes |
| `CONTRIBUTING.md` | How to run and submit benchmarks | Yes |
| `index.html` | Static data visualization | Only when asked |
| `.github/ISSUE_TEMPLATE/` | Submission form | Rarely |

## CSV Format

18 columns, strict order: `device, vram_gb, os, engine, engine_version, model, quantization, prompt_tokens, generation_tokens, prompt_eval_tps, generation_tps, batch_size, n_gpu_layers, flash_attention, power_draw_w, date_tested, video_url, notes`

Every row must have exactly 18 fields. Empty fields for missing data — never omit a column.

## Critical Rules

1. **Never fabricate benchmark numbers.** Every value must come from real benchmark output.
2. **Append-only for data.** New rows go at the bottom. Never re-sort, reorder, or reformat existing rows.
3. **Leave fields empty rather than guess.** Wrong data is worse than missing data.
4. **llama.cpp is the baseline.** Every device should have llama.cpp results first. Other engines are welcome as supplementary rows — always fill the `engine` column.
5. **Include evidence.** Any benchmark submission must include raw terminal output.
6. **Compare carefully.** Default to llama.cpp rows for hardware comparisons. Cross-engine comparisons must control for device, model, and quantization.

## For Analysis Tasks

- `benchmarks.csv` is valid RFC 4180 CSV. Parse it directly.
- The `notes` column distinguishes "live chat" (interactive) from "llama-bench" (formal) results — always account for this.
- The `engine` column distinguishes inference engines — default to llama.cpp rows for apples-to-apples hardware comparisons.
- Comparisons across devices should control for engine, model, quantization, and context length.
- Source videos are linked per row — cite them when presenting results.
