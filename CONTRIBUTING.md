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
4. Open a Pull Request with your llama-bench terminal output in the PR description

---

## Before You Test

1. **Use llama.cpp** — This repo standardizes on llama.cpp for comparability. Other engines (Ollama, LM Studio, vLLM) use different backends and the numbers aren't directly comparable.
2. **Use GGUF models** — Note the exact quantization you used.
3. **Close other GPU workloads** — No games, no other inference servers, no video encoding.
4. **Reboot before testing** — Eliminates memory fragmentation and background process noise.

## How to Run the Benchmark

### Step 1: Build llama.cpp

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

### Step 2: Download a model

Download a GGUF model from Hugging Face. Example:
```bash
# Install huggingface-cli if you don't have it
pip install huggingface-hub

# Download a model (replace with the model you want to test)
huggingface-cli download <repo-id> <filename>.gguf --local-dir models/
```

### Step 3: Run llama-bench

```bash
./build/bin/llama-bench -m models/<your-model>.gguf -p 512 -n 128 -r 3
```

Flags explained:
- `-m` — path to your GGUF model file
- `-p 512` — prompt length (512 tokens input)
- `-n 128` — generation length (128 tokens output)
- `-r 3` — repeat 3 times and average

### Step 4: Record the output

The output looks something like this:
```
| model                 |   size |  params | backend |  ngl |  test |       t/s |
|-----------------------|-------:|--------:|---------|-----:|------:|----------:|
| qwen3.6 635B-A3B Q4_KM | 20.1 GiB | 635.40 B | CUDA    |   99 |   pp512 |  7300.12 |
| qwen3.6 635B-A3B Q4_KM | 20.1 GiB | 635.40 B | CUDA    |   99 |   tg128 |   240.45 |
```

- **pp512** = prompt eval speed (tokens/sec)
- **tg128** = generation speed (tokens/sec)

### Step 5: Get your llama.cpp version

```bash
git log --oneline -1
```

This gives you something like `a1b2c3d some commit message` — record the hash (`a1b2c3d`).

### Step 6: (Optional) Record power draw

During the benchmark, in another terminal:
```bash
# NVIDIA
nvidia-smi --query-gpu=power.draw --format=csv,noheader -l 1

# AMD
rocm-smi --showpower
```

---

## What We Need From You

| Field | Required? | Where to Find It |
|---|---|---|
| Device name | Yes | Your GPU or SoC name (e.g., RTX 4070 Ti) |
| VRAM (GB) | Yes | `nvidia-smi` or system specs |
| OS | Yes | Linux, macOS, or Windows |
| llama.cpp version | Yes | `git log --oneline -1` |
| Model name | Yes | Exact name from Hugging Face |
| Quantization | Yes | From the GGUF filename (e.g., Q4_K_M) |
| Prompt tokens | Yes | Your `-p` flag value (default: 512) |
| Generation tokens | Yes | Your `-n` flag value (default: 128) |
| Prompt eval t/s | Yes | The `pp` number from llama-bench |
| Generation t/s | Yes | The `tg` number from llama-bench |
| Terminal output | Yes | Copy-paste the full llama-bench output |
| Batch size | Nice to have | Your `-b` flag value (default: 2048) |
| GPU layers | Nice to have | Your `-ngl` flag value (-1 = all) |
| Flash attention | Nice to have | yes or no |
| Power draw (watts) | Optional | `nvidia-smi` during the run |

## What NOT to Submit

- Results from Ollama, LM Studio, or other wrappers (they add overhead and aren't comparable)
- Results without specifying the quantization
- Results where other heavy GPU processes were running
- Synthetic or estimated numbers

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
