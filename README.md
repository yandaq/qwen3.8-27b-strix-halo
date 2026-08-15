# Qwen3.8-27B on Strix Halo

Tuned llama.cpp configurations for running **Qwen3.8-27B** on an AMD **Ryzen AI
Max+ 395** ("Strix Halo") box — a GMKtec EVO-X2 with 128 GB of unified memory —
plus the benchmark harness and the measurements behind them.

| Quant | Publisher | Size | Throughput | Recipe |
|---|---|---:|---:|---|
| Q4_K_M | lmstudio-community | 16.80 GB | **26.47 t/s** | [4-bit recipe](qwen3.8-27b-4bit-strix-halo-recipe.md) |
| UD-Q4_K_XL | unsloth | 17.92 GB | **26.26 t/s** | — same speed as above |
| UD-Q8_K_XL | unsloth | 31.45 GB | **15.20 t/s** | [8-bit recipe](qwen3.8-27b-8bit-strix-halo-recipe.md) |
| BF16 | unsloth | 54.66 GB | **10.50 t/s** | — |

Mean across prose/code/json prompt families, warm, thinking off, natural
stopping. Full tables and method in **[benchmark.md](benchmark.md)**.

**Qwen publish no GGUFs for this model** — every quant above is a third-party
conversion, from the `lmstudio-community` or `unsloth` Hugging Face orgs, and
each row says which. The official `Qwen/Qwen3.8-27B-FP8` release is safetensors,
which llama.cpp cannot load, so it isn't benchmarked here.

---

## The short version

Three things account for nearly all the performance:

1. **Use the model's built-in MTP head.** `--spec-type draft-mtp` roughly
   doubles throughput — 12.5 → 26.5 t/s — with no separate draft model needed.
   Everything else is a rounding error next to this.
2. **Use Vulkan, not ROCm.** Counterintuitive on an AMD box, and *model
   specific*: the same machine is 35–50% faster on ROCm for Qwen3.6-27B. Here,
   raw decode ties (both saturate memory bandwidth) but Vulkan is 29% ahead on
   speculative verification.
3. **Stop tuning after that.** Decode is memory-bandwidth-bound, so MTP
   acceptance rate is effectively the only lever. Batch/ubatch, threads, KV
   cache type, RADV env knobs, context size and sampling temperature all landed
   within noise.

And the one that will waste your afternoon: **a speculative-decoding benchmark
that doesn't inspect its own output can be measuring garbage.** At draft depth
6+ this setup reports a rock-solid, reproducible ~35 t/s while emitting
`"1. 1. 1. ..."` — which the draft head predicts perfectly. See
[Traps](benchmark.md#traps).

---

## Hardware this was measured on

| | |
|---|---|
| Machine | GMKtec NucBox EVO-X2 |
| SoC | AMD Ryzen AI Max+ 395 ("Strix Halo"), 16C/32T |
| iGPU | Radeon 8060S (gfx1151) |
| Memory | 128 GB LPDDR5X-8000, 8-channel — ~239 GB/s measured read |
| Memory split | 2 GB UMA VRAM + 104 GB GTT (`ttm.pages_limit` boot param) |
| OS | Ubuntu 26.04 LTS, kernel 7.0.0-29 |
| llama.cpp | LM Studio's `llama.cpp-linux-x86_64-vulkan-avx2-2.28.2` build |

Other Strix Halo machines should land close, but the memory split and the
Vulkan-vs-ROCm result are worth re-checking on your own box.

---

## Contents

| File | What it is |
|---|---|
| [`benchmark.md`](benchmark.md) | Full results, method, supporting sweeps, and the traps |
| [`qwen3.8-27b-4bit-strix-halo-recipe.md`](qwen3.8-27b-4bit-strix-halo-recipe.md) | The fast config — start here |
| [`qwen3.8-27b-8bit-strix-halo-recipe.md`](qwen3.8-27b-8bit-strix-halo-recipe.md) | 8-bit, and why it costs 43% |
| [`qwen38-serve`](qwen38-serve) | Serves the 4-bit on `:8082` |
| [`qwen38-8bit-serve`](qwen38-8bit-serve) | Serves the 8-bit on `:8083` |
| [`qwen38-serve-router`](qwen38-serve-router) | Serves both from one endpoint, loaded on demand |
| [`qwen38-models.ini`](qwen38-models.ini) | Per-model presets for router mode |
| [`qwen38-bench`](qwen38-bench) | The benchmark harness that produced every number here |

### Paths

The scripts default to an LM Studio layout under `$HOME/.lmstudio` and take
every path from the environment, so on a different machine you set a variable
rather than editing files:

```bash
LMSTUDIO=/mnt/models/.lmstudio qwen38-serve    # different LM Studio root
BACKEND=/opt/llama.cpp qwen38-serve            # llama.cpp built yourself
MODEL=/path/to/some.gguf qwen38-serve          # any other gguf
```

`LMSTUDIO`, `BACKEND`, `VENDOR`, `MODEL`, `WEBUI`, `PORT`, `CTX` and `REASONING`
are all overridable. The scripts fail with a clear message if the backend or
model isn't where they expect, and skip the Web UI if that bundle is absent.

## Quick start

```bash
qwen38-serve                 # 4-bit  on :8082, ~26.5 t/s
qwen38-8bit-serve            # 8-bit  on :8083, ~15.2 t/s
PORT=9000 REASONING=low qwen38-serve   # env overrides; extra flags pass through
```

Both expose an OpenAI-compatible API and a static llama.cpp Web UI at `/`.

Run them together if you want both quants live — 65 GB of the 104 GB GTT, and an
idle model costs the other nothing. **Don't send requests to both at once**: one
iGPU, so they contend and each drops to ~7 t/s.

## Router mode

llama.cpp can also serve **both quants from a single endpoint**, listing them at
`/v1/models` and spawning a child server per model on demand:

```bash
qwen38-serve-router          # both quants on :8082
curl -s localhost:8082/v1/models
#   qwen3.8-27b-q4   aliases: [default, qwen3.8-27b]
#   qwen3.8-27b-q8   aliases: [qwen3.8-27b-8bit]
```

Per-model flags live in [`qwen38-models.ini`](qwen38-models.ini). Two
differences from the single-model servers: the `model` field becomes
**mandatory** (the router returns 400 on a missing or unknown name, where a
single-model server ignores it), and only `MODELS_MAX` quants stay resident —
default 1, so switching costs a cold load of ~10s for the 4-bit or ~18s for the
8-bit.

Requires a llama.cpp build with `--models-preset` / `--models-dir`.

## Reproducing the numbers

```bash
qwen38-bench /path/to/Qwen3.8-27B-Q4_K_M.gguf     "lmstudio-community Q4_K_M" 4
qwen38-bench /path/to/Qwen3.8-27B-UD-Q4_K_XL.gguf "unsloth UD-Q4_K_XL"        4
qwen38-bench /path/to/Qwen3.8-27B-UD-Q8_K_XL.gguf "unsloth UD-Q8_K_XL"        4
qwen38-bench /path/to/Qwen3.8-27B-BF16-00001-of-00002.gguf "unsloth BF16"     4
```

Stop the other servers first — a second resident-and-busy server halves both
numbers. The harness starts its own llama-server on `:48096`, waits for health,
discards a warmup run (Vulkan JITs shaders on first use), runs three prompt
families three times each through `/v1/chat/completions` with thinking off, and
rejects any run whose output has degenerated.

Method and rationale: [benchmark.md](benchmark.md#method).

## License

Apache 2.0 — see [LICENSE](LICENSE).

## About the model

Qwen3.8-27B, released 2026-08-13. Architecture `qwen35`: 27.3B parameters, 65
blocks, full-attention interval of 4 (linear attention on 3 of every 4 layers),
262144 native context, and a built-in MTP draft head — which is what makes the
speculative-decoding setup here possible without a second model.
