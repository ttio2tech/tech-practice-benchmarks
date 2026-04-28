# Contributing Benchmarks

Community-submitted benchmarks help everyone find the right hardware for local AI. Here's how to submit yours.

## Before You Test

1. **Use llama.cpp** — This repo standardizes on llama.cpp for comparability. Other engines (Ollama, vLLM, etc.) use different backends and the numbers aren't directly comparable.
2. **Use GGUF models** — Download the exact quantization listed, or note the specific quant you used.
3. **Close other GPU workloads** — No games, no other inference servers, no video encoding.
4. **Reboot before testing** — Eliminates memory fragmentation and background process noise.

## How to Run the Benchmark

```bash
# Build llama.cpp (Linux + NVIDIA)
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
cmake -B build -DGGML_CUDA=ON
cmake --build build --config Release -j$(nproc)

# Build llama.cpp (macOS)
cmake -B build -DGGML_METAL=ON
cmake --build build --config Release -j$(sysctl -n hw.ncpu)

# Run the benchmark
./build/bin/llama-bench -m /path/to/model.gguf -p 512 -n 128 -r 3
```

Record the output — it gives you prompt eval and generation speeds.

## Submitting a PR

1. Fork this repository
2. Add your row(s) to `benchmarks.csv`
3. Fill in every column you can — leave blank what you can't measure
4. Open a Pull Request with:
   - Device name and specs
   - Screenshot or terminal output of the llama-bench run
   - Any notes about your setup

## CSV Column Guide

| Column | Required? | How to Get It |
|---|---|---|
| `device` | Yes | Your GPU or SoC name |
| `vram_gb` | Yes | `nvidia-smi` or system specs |
| `os` | Yes | Linux, macOS, Windows |
| `engine` | Yes | llama.cpp |
| `engine_version` | Preferred | `git log --oneline -1` in the llama.cpp directory |
| `model` | Yes | Model name from Hugging Face |
| `quantization` | Yes | From the GGUF filename (e.g., Q4_K_M) |
| `prompt_tokens` | Yes | The `-p` flag value |
| `generation_tokens` | Yes | The `-n` flag value |
| `prompt_eval_tps` | Yes | From llama-bench output |
| `generation_tps` | Yes | From llama-bench output |
| `batch_size` | Preferred | The `-b` flag value (default 2048) |
| `n_gpu_layers` | Preferred | The `-ngl` flag value (-1 = all layers) |
| `flash_attention` | Preferred | yes/no |
| `power_draw_w` | Optional | `nvidia-smi` during the run |
| `date_tested` | Yes | YYYY-MM-DD |
| `video_url` | Optional | If you recorded it |
| `notes` | Optional | Anything unusual about the run |

## What NOT to Submit

- Results from Ollama, LM Studio, or other wrappers (they add overhead and aren't comparable)
- Results without specifying the quantization
- Results where other heavy processes were running
- Synthetic or estimated numbers

## Questions?

Open an issue or drop a comment on the latest [Tech-Practice video](https://www.youtube.com/@tech-practice9805).
