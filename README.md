# Tech-Practice Benchmarks

Reproducible local AI benchmarks across consumer GPUs and Apple Silicon.

Core data comes from real hardware testing on the [Tech-Practice](https://www.youtube.com/@tech-practice9805) YouTube channel using [llama.cpp](https://github.com/ggerganov/llama.cpp) compiled from source. Community contributions from other engines (Ollama, vLLM, ExLlamaV2, LM Studio, MLX, etc.) are also welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Quick Links

- **[View Benchmarks](benchmarks.csv)** — GitHub renders this as a searchable, sortable table
- **[Submit Your Results (Easy Form)](../../issues/new?template=submit-benchmark.yml)** — fill out a form, no git required
- **[Submit via Pull Request](CONTRIBUTING.md)** — for advanced users
- **[Test Methodology](#test-methodology)**
- **[Full Instructions](CONTRIBUTING.md)** — how to run the benchmark step by step

## Latest Results: Qwen 3.6 635B-A3B (Q4_KM)

| Device | VRAM | Generation (t/s) | Prompt Eval (t/s) | Type |
|---|---|---|---|---|
| RTX 5090 | 32 GB | 220–240 | ~7,300 | GPU |
| RTX 4090 | 24 GB | 168–180 | ~6,600–6,700 | GPU |
| RTX 3090 | 24 GB | 137–144 | ~3,000–3,700 | GPU |
| Mac M5 Max | 128 GB | 81–95 | ~2,000–3,000 | Unified |

Source video: [RTX 3090 vs 4090 vs 5090 vs Mac M5 Max](https://www.youtube.com/watch?v=3vdM73WV7BI)

## How to Use the Data

**Browse on GitHub:** Click [benchmarks.csv](benchmarks.csv) — GitHub renders it as an interactive table with search.

**Download:** Click the "Download raw file" button on the CSV page, or:
```bash
curl -O https://raw.githubusercontent.com/ttio2tech/tech-practice-benchmarks/main/benchmarks.csv
```

**Use in code:**
```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/ttio2tech/tech-practice-benchmarks/main/benchmarks.csv")
df[df["device"] == "RTX 5090"]
```

## Test Methodology

All first-party benchmarks use llama.cpp compiled from source to ensure reproducibility. Community contributions may use other engines — see the `engine` column in the CSV.

### Build (llama.cpp)

llama.cpp is compiled from source on each platform:

```bash
# Linux (NVIDIA)
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
cmake -B build -DGGML_CUDA=ON
cmake --build build --config Release -j$(nproc)

# macOS (Apple Silicon)
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
cmake -B build -DGGML_METAL=ON
cmake --build build --config Release -j$(sysctl -n hw.ncpu)
```

### Models

All models are GGUF format downloaded from Hugging Face. The specific quantization and source URL are recorded in each benchmark entry.

### Benchmarking

Two types of measurements are recorded:

1. **Live chat** — Interactive generation speed observed during real conversation
2. **llama-bench** — Formal benchmarking using llama.cpp's built-in `llama-bench` tool:

```bash
./build/bin/llama-bench -m model.gguf -p 512 -n 128 -r 3
```

- `-p` — prompt tokens (input length)
- `-n` — generation tokens (output length)
- `-r` — repetitions (results are averaged)

### Environment

- All NVIDIA tests run on Linux with the latest stable NVIDIA driver
- All Mac tests run on the latest macOS release
- No other GPU-intensive workloads running during tests
- System is rebooted before benchmark runs

## CSV Schema

| Column | Description | Example |
|---|---|---|
| `device` | Hardware name | RTX 5090 |
| `vram_gb` | VRAM or unified memory in GB | 32 |
| `os` | Operating system | Linux |
| `engine` | Inference engine | llama.cpp, ollama, vllm, exllamav2, lm-studio, mlx |
| `engine_version` | Build hash or version tag | b5678 |
| `model` | Model name and variant | Qwen3.6-635B-A3B |
| `quantization` | Quantization method | Q4_KM |
| `prompt_tokens` | Input/prompt token count | 512 |
| `generation_tokens` | Output/generation token count | 128 |
| `prompt_eval_tps` | Prompt evaluation speed (tokens/sec) | 7300 |
| `generation_tps` | Text generation speed (tokens/sec) | 220 |
| `batch_size` | Batch size used | 512 |
| `n_gpu_layers` | Number of layers offloaded to GPU | -1 |
| `flash_attention` | Flash attention enabled | yes |
| `power_draw_w` | GPU power draw in watts | 350 |
| `date_tested` | Date of test (YYYY-MM-DD) | 2026-04-25 |
| `video_url` | Link to source video with timestamp | https://youtube.com/watch?v=... |
| `notes` | Additional context | llama-bench run, longer context |

## Hardware Tested

- NVIDIA RTX 5090 (32 GB)
- NVIDIA RTX 4090 (24 GB)
- NVIDIA RTX 3090 (24 GB)
- Apple Mac M5 Max (128 GB unified)

More devices coming with each video.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to submit your own benchmark results.

## License

Data is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You can use, share, and adapt the data with attribution.
