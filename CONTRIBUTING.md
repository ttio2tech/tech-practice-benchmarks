# Contributing Benchmarks

Community-submitted benchmarks help everyone find the right hardware for local AI. There are two ways to submit — pick whichever is easier for you.

## Option A: Submit via Form (Easiest)

No git knowledge required. Takes 5 minutes.

1. **Run the benchmark** (see [How to Run](#how-to-run-the-benchmark) below)
2. **Go to** [Submit Benchmark Result](../../issues/new?template=submit-benchmark.yml)
3. **Fill out the form** — paste your terminal output, we'll verify and add it
4. Done. We'll add your result to the database and credit you in the commit.

## Option B: Submit via Pull Request (Advanced)

If you're comfortable with git:

1. Fork this repository
2. Add your row(s) to `benchmarks.csv`
3. Fill in every column you can — leave blank what you can't measure
4. Open a Pull Request with your benchmark terminal output in the PR description

---

## Before You Test

1. **Pick your engine** — llama.cpp is our baseline (and preferred for comparability). We also accept results from Ollama, vLLM, ExLlamaV2, LM Studio, MLX, and other engines — just make sure to record which engine and version you used.
2. **Note the exact model and quantization** — Use GGUF for llama.cpp. Other engines may use different formats — record what you used.
3. **Close other GPU workloads** — No games, no other inference servers, no video encoding.
4. **Reboot before testing** — Eliminates memory fragmentation and background process noise.

> **Why llama.cpp as baseline?** It runs on every platform, builds from source, and gives the most controlled measurement. If you're adding a new device, start with llama.cpp so we have an apples-to-apples comparison, then add other engines as supplementary rows.

## How to Run the Benchmark

### For llama.cpp (Baseline)

#### Step 1: Build llama.cpp

```bash
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
```

**NVIDIA (Linux/Windows):**
```bash
cmake -B build -DGGML_CUDA=ON
cmake --build build --config Release -j$(nproc)
```

**Apple Silicon (macOS):**
```bash
cmake -B build -DGGML_METAL=ON
cmake --build build --config Release -j$(sysctl -n hw.ncpu)
```

**AMD (Linux, ROCm):**
```bash
cmake -B build -DGGML_HIP=ON
cmake --build build --config Release -j$(nproc)
```

#### Step 2: Download a model

Download a GGUF model from Hugging Face. Example:
```bash
# Install huggingface-cli if you don't have it
pip install huggingface-hub

# Download a model (replace with the model you want to test)
huggingface-cli download <repo-id> <filename>.gguf --local-dir models/
```

#### Step 3: Run llama-bench

```bash
./build/bin/llama-bench -m models/<your-model>.gguf -p 512 -n 128 -r 3
```

Flags explained:
- `-m` — path to your GGUF model file
- `-p 512` — prompt length (512 tokens input)
- `-n 128` — generation length (128 tokens output)
- `-r 3` — repeat 3 times and average

#### Step 4: Record the output

The output looks something like this:
```
| model                 |   size |  params | backend |  ngl |  test |       t/s |
|-----------------------|-------:|--------:|---------|-----:|------:|----------:|
| qwen3.6 635B-A3B Q4_KM | 20.1 GiB | 635.40 B | CUDA    |   99 |   pp512 |  7300.12 |
| qwen3.6 635B-A3B Q4_KM | 20.1 GiB | 635.40 B | CUDA    |   99 |   tg128 |   240.45 |
```

- **pp512** = prompt eval speed (tokens/sec)
- **tg128** = generation speed (tokens/sec)

#### Step 5: Get your llama.cpp version

```bash
git log --oneline -1
```

This gives you something like `a1b2c3d some commit message` — record the hash (`a1b2c3d`).

#### Step 6: (Optional) Record power draw

During the benchmark, in another terminal:
```bash
# NVIDIA
nvidia-smi --query-gpu=power.draw --format=csv,noheader -l 1

# AMD
rocm-smi --showpower
```

### For Other Engines (Ollama, vLLM, ExLlamaV2, LM Studio, MLX, etc.)

We welcome benchmarks from any inference engine. The key requirements:

1. **Record the engine name and version** — e.g., `ollama` version `0.6.2`, or `vllm` version `0.8.1`
2. **Use the engine's own benchmarking method** — for Ollama, record the eval rates shown during generation; for vLLM, use its built-in benchmarking; etc.
3. **Copy-paste the raw output** — we need terminal output as evidence, just like llama.cpp
4. **Note any engine-specific settings** in the `notes` column (e.g., tensor parallelism, KV cache config)

The CSV columns are the same for all engines. Fill in what you can, leave the rest empty.

---

## What We Need From You

| Field | Required? | Where to Find It |
|---|---|---|
| Device name | Yes | Your GPU or SoC name (e.g., RTX 4070 Ti) |
| VRAM (GB) | Yes | `nvidia-smi` or system specs |
| OS | Yes | Linux, macOS, or Windows |
| Engine name | Yes | `llama.cpp`, `ollama`, `vllm`, etc. |
| Engine version | Yes | `git log --oneline -1` or `ollama --version`, etc. |
| Model name | Yes | Exact name from Hugging Face |
| Quantization | Yes | From the GGUF filename (e.g., Q4_K_M) |
| Prompt tokens | Yes | Your `-p` flag value (default: 512) |
| Generation tokens | Yes | Your `-n` flag value (default: 128) |
| Prompt eval t/s | Yes | The `pp` number from llama-bench, or equivalent from your engine |
| Generation t/s | Yes | The `tg` number from llama-bench, or equivalent from your engine |
| Terminal output | Yes | Copy-paste the full benchmark output |
| Batch size | Nice to have | Your `-b` flag value (default: 2048) |
| GPU layers | Nice to have | Your `-ngl` flag value (-1 = all) |
| Flash attention | Nice to have | yes or no |
| Power draw (watts) | Optional | `nvidia-smi` during the run |

## What NOT to Submit

- Results without specifying the engine and version
- Results without specifying the quantization or model format
- Results where other heavy GPU processes were running
- Synthetic or estimated numbers
- Results without raw terminal output as evidence

## Hardware We'd Love to See

We already have RTX 5090, 4090, 3090, and Mac M5 Max. These would be great additions:

- RTX 4080, 4070 Ti, 4060 Ti
- RTX 3080, 3070, 3060
- AMD RX 7900 XTX, 7800 XT
- Mac M4 Pro, M3 Max, M2 Ultra
- Intel Arc GPUs
- Older Macs (M1, M2)
- Laptops (specify the model!)
- Any exotic hardware

## Questions?

- [Open an issue](../../issues) for questions about testing
- Drop a comment on the latest [Tech-Practice video](https://www.youtube.com/@tech-practice9805)
