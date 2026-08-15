# Qwen3.8-27B on Strix Halo — Benchmark Results

Measured on a GMKtec EVO-X2 (AMD Ryzen AI Max+ 395, Radeon 8060S) between
2026-08-13 and 2026-08-15, using llama.cpp with the model's built-in MTP
speculative-decoding head.

Headline: **26.47 t/s on the 4-bit quant, 15.20 t/s on the 8-bit**, both with
speculative decoding on and thinking off.

---

## Test system

| | |
|---|---|
| Machine | GMKtec NucBox EVO-X2 |
| SoC | AMD Ryzen AI Max+ 395 ("Strix Halo"), 16C/32T |
| iGPU | Radeon 8060S (gfx1151), PCI `1002:1586` |
| Memory | 128 GB LPDDR5X-8000, 8-channel — ~256 GB/s theoretical, ~239 GB/s measured read |
| Memory split | 2 GB UMA VRAM + 104 GB GTT (`ttm.pages_limit` boot param) |
| OS | Ubuntu 26.04 LTS, kernel 7.0.0-29-generic |
| Backend | llama.cpp, Vulkan (RADV) — LM Studio build `llama.cpp-linux-x86_64-vulkan-avx2-2.28.2`, fingerprint `b1-fe2adf0` |
| CPU profile | `powerprofilesctl set performance` (see [Traps](#traps)) |

## Model

Qwen3.8-27B, released 2026-08-13. Architecture string `qwen35`: 65 blocks,
full-attention interval of 4 (so linear attention on 3 of every 4 layers),
262144 native context, and a **built-in MTP draft head** — which is what makes
speculative decoding possible without a separate draft model.

| Quant | Source repo | File size | bits/param |
|---|---|---:|---:|
| Q4_K_M | `lmstudio-community/Qwen3.8-27B-GGUF` | 16.80 GB | 4.92 |
| UD-Q8_K_XL | `unsloth/Qwen3.8-27B-GGUF` | 31.45 GB | 9.21 |

Both report 27,320,697,856 parameters and `n_ctx_train` 262144.

> The 8-bit file reports its ftype as `Q4_K - Medium` in `/v1/models`. That is
> the header label on unsloth's mixed UD build, not a sign the wrong file
> loaded — check the 31.45 GB size instead.

---

## Method

Numbers come from `qwen38-bench` in this repo. It is deliberately picky, because
several obvious ways to benchmark this model give wrong answers:

- **Requests go through `/v1/chat/completions`, not `/completion`.** The raw
  endpoint skips the chat template entirely — no `<|im_start|>` structure, no
  `<think>` block. It reads *lower* (22.1 vs 26.4 t/s) **and ranks configurations
  differently**, so tuning against it leads you to the wrong config. Properly
  formatted chat output appears more predictable to the MTP head.
- **Thinking is disabled** via `chat_template_kwargs: {"enable_thinking": false}`,
  verified through `/apply-template` rather than assumed. It drops the
  reasoning-effort system block (297 → 71 chars) and pre-closes
  `<think>\n\n</think>`.
- **The first generation is discarded.** Vulkan JITs its shaders on first use; a
  cold run reads roughly a third of warm speed.
- **Natural stopping**, no `ignore_eos`, `max_tokens` 1024.
- **Three prompt families** — prose, code, json — three runs each, mean reported.
  Sampling is Qwen-recommended: `temperature 0.7, top_p 0.8, top_k 20, seed 42`.
- **Every run is checked for degeneration** (see [Traps](#traps)): the fraction
  of distinct 30-character windows in the output must be ≥ 0.5, or the run is
  discarded rather than averaged in.

Both benchmark runs below had the GPU entirely to themselves.

---

## Results

Server config for both: Vulkan, `--spec-type draft-mtp --spec-draft-n-max 4
--spec-draft-p-min 0.2`, `--ctx-size 262144`, flash attention on, f16 KV cache,
`--kv-unified`, `--no-mmap`.

### 4-bit — Q4_K_M

```
prompt  decode t/s  gen tok prefill s   gen s  eff t/s   uniq  accept
prose        23.13     1024      0.15   44.27    23.05  0.996    0.57
code         29.53     1024      0.24   34.68    29.33  0.943    0.80
json         26.76      862      0.25   32.22    26.55  0.949    0.70
MEAN         26.47
```

### 8-bit — UD-Q8_K_XL

```
prompt  decode t/s  gen tok prefill s   gen s  eff t/s   uniq  accept
prose        13.20     1024      0.22   77.56    13.16  0.924    0.55
code         17.05     1024      0.30   60.05    16.97  0.935    0.78
json         15.34      882      0.33   57.50    15.25  0.967    0.68
MEAN         15.20
```

`accept` is the MTP draft acceptance rate. `uniq` is the degeneration guard.
`eff t/s` is generated tokens over total wall clock including prefill — nearly
identical to decode here only because these prompts are short; see
[Prefill dominates long prompts](#prefill-dominates-long-prompts).

An independent earlier run of the 4-bit on the same harness gave a 26.4 mean
(prose 24.1, code 28.7, json 26.3) — the two agree within noise.

### 8-bit vs 4-bit

The 8-bit runs at **57.4%** of the 4-bit's speed.

That is exactly what memory bandwidth predicts and nothing more. The file is
**1.87× larger**, and decode on this box is bandwidth-bound, which predicts
53.4%. Measured 57.4% is marginally *better* than the naive prediction.

Critically, **draft acceptance is within 0.02 on every prompt family**
(0.55/0.78/0.68 vs 0.57/0.80/0.70). Speculative decoding works just as well at
8-bit as at 4-bit — there is no tuning win hiding in the spec settings for the
larger quant. If you want it faster, you need a smaller file.

Code is the fastest family on both quants for the same reason: it has the
highest draft acceptance, because code is the most predictable text.

---

## Supporting measurements

Each of these was run separately while tuning the 4-bit; they are what the
recommended config is built on.

### Vulkan beats ROCm here — and that reverses the box's usual behaviour

| Backend | Decode, no speculation | Decode, MTP speculation |
|---|---:|---:|
| Vulkan (RADV) | ~12.5 t/s | **24.1 t/s** |
| ROCm | ~12.5 t/s | 18.7 t/s |

Raw decode ties, because both saturate memory bandwidth (16.8 GB × 12.5 t/s ≈
210 GB/s against a ~239 GB/s ceiling). The entire gap is in **speculative
verification**, where Vulkan is 29% ahead.

This is the opposite of what the same machine does on other models — on
Qwen3.6-27B the ROCm backend decodes 35–50% faster than Vulkan. **Benchmark both
backends per model. "ROCm is faster on Strix Halo" is not a property of the
box.**

### Draft depth: 3 and 4 are equivalent, ≥6 is a trap

| `--spec-draft-n-max` | Mean t/s |
|---|---:|
| 3 | 26.37 |
| 4 | 26.46 |
| ≥6 | *appears* ~35 — see [Traps](#traps) |

3 and 4 trade places per family; the difference is noise. Either is fine.

An earlier measurement through the raw `/completion` endpoint with `ignore_eos`
and a forced 300 tokens showed a large gap (22.07 vs 18.69). That gap did **not**
survive the move to the chat-template path, and the responsible variable was
never isolated. It is a good illustration of why the endpoint choice matters.

### Draft probability threshold: `--spec-draft-p-min`

| p-min | t/s |
|---|---:|
| 0.95 | 19.6 |
| 0.75 | 21.8 |
| 0.6 | 22.6 |
| 0.4 | 23.8 |
| ≤ 0.3 | plateau |

0.2 is used in the recipes — anywhere on the plateau works.

### Context size is free; prefill is not

`--ctx-size 262144` decodes identically to `40960` (18.68 vs 18.69 t/s in that
test) with flash attention on. It costs about 16 GB of extra GTT (33.9 GB vs
18.3 GB total). There is no throughput reason to shrink context.

#### Prefill dominates long prompts

Decode holds up as context grows — 22.4 t/s at zero context, 19.9 t/s at 26k.
But **prefill only runs at 240–300 t/s**, so 26k of history costs about **109
seconds to first token**. Generated-tokens-over-wall-clock therefore reads 8–16
t/s on a cold long prompt even while decode is a genuine 22.

Prompt caching does work correctly, including with this model's hybrid linear
attention and across multi-turn `/v1/chat/completions`, so only genuinely new
tokens re-prefill. This cost lands on the first turn, not every turn.

### Thinking off is worth a lot

Thinking off gives the 26.4 t/s mean above. The template defaults to
`reasoning_effort: xhigh`, which burns a large number of tokens before the
answer begins — the throughput figure barely moves but time-to-answer collapses.

### Quant choice within 4-bit

`lmstudio-community/Q4_K_M` (16.80 GB) beats `unsloth/UD-Q4_K_XL` (17.9 GB) —
24.1 vs 20.5 t/s — purely because it is smaller. Bandwidth-bound means bytes win.

### What did *not* matter

Batch and ubatch size, thread count, KV cache type, flash-attention toggling,
RADV environment knobs, context size, prompt depth, and sampling temperature all
landed within noise. Decode is bandwidth-bound, so **MTP acceptance rate is
essentially the only lever.** Don't re-sweep these.

---

## Traps

Four ways to get a confidently wrong number on this hardware.

### 1. Fake throughput from degeneration

`--spec-draft-n-max 6` or higher on Vulkan reports a reproducible **~35 t/s** —
and the output is garbage, collapsing into `"1. 1. 1. ..."` which the draft head
predicts perfectly. Faster nonsense is still nonsense.

It reproduced identically across fresh server instances, so **consistency is not
evidence of validity.** The guard used here is the fraction of distinct 30-char
windows in the output: degenerate runs score 0.004–0.036, healthy runs 0.92+.
Reject anything below 0.5.

Any speculative-decoding benchmark that doesn't inspect its own output can be
measuring this.

### 2. Vulkan shader JIT

A cold first generation reads ~20 t/s against ~35 warm for the same config.
Always discard a warmup run.

### 3. Benchmarking the wrong endpoint

`/completion` bypasses the chat template and both understates throughput and
reorders the configuration ranking. Benchmark the endpoint you will actually
serve from.

### 4. Silent runtime reversion (LM Studio users)

LM Studio's GGUF runtime selection can silently revert from ROCm to Vulkan after
an app restart or reboot — same model, same config, ~40% different decode.
Check with `lms runtime ls`. On this model Vulkan is what you want anyway, but
the reversion is worth knowing about when a benchmark inexplicably shifts.

Relatedly, the BIOS performance setting does not survive a reboot on this box,
and `power-profiles-daemon` owns the governor — poking `scaling_governor` or
`cpupower` directly gets silently overridden. Use
`powerprofilesctl set performance`.

---

## Reproducing

```bash
# stop anything else using the GPU first — a second resident server
# halves both numbers
qwen38-bench /path/to/Qwen3.8-27B-Q4_K_M.gguf        "Q4_K_M"     4
qwen38-bench /path/to/Qwen3.8-27B-UD-Q8_K_XL.gguf    "UD-Q8_K_XL" 4
```

`qwen38-bench` starts its own llama-server on port 48096, waits for health,
discards a warmup, and prints the tables above. Paths inside the script are
absolute — edit `BACKEND` and `VENDOR` to point at your own llama.cpp build.
