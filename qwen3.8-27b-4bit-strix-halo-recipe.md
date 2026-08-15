# Recipe: Qwen3.8-27B 4-bit on Strix Halo

**Result: 26.47 t/s** (prose 23.1, code 29.5, json 26.8), 128k context, on a
GMKtec EVO-X2 / Ryzen AI Max+ 395.

This is the fast configuration. Take this one unless you specifically need 8-bit
quality — see [the 8-bit recipe](qwen3.8-27b-8bit-strix-halo-recipe.md) for that
trade.

---

## Ingredients

**Model** — `lmstudio-community/Qwen3.8-27B-GGUF`, file
`Qwen3.8-27B-Q4_K_M.gguf` (16.80 GB). Note the publisher: Qwen ship no GGUFs of
this model, so every option here is a third-party conversion.

`unsloth/Qwen3.8-27B-GGUF`'s `UD-Q4_K_XL` (17.92 GB) is an equally good choice —
it measures 26.26 t/s against this file's 26.47, a 0.8% difference that is inside
noise. Pick between them on quality, not speed.

**Backend** — llama.cpp built with **Vulkan**, not ROCm.

This is counterintuitive on an AMD box and it is model-specific: on Qwen3.6-27B
this same machine runs 35–50% *faster* on ROCm. For Qwen3.8-27B, raw decode ties
at ~12.5 t/s (both saturate bandwidth) but speculative verification runs 24.1 on
Vulkan against 18.7 on ROCm. Benchmark both per model.

Flags below are from LM Studio's `llama.cpp-linux-x86_64-vulkan-avx2-2.28.2`
build; upstream llama.cpp releases may spell some differently.

**The MTP head** — Qwen3.8-27B ships a built-in multi-token-prediction draft
head, so speculative decoding needs no separate draft model. This roughly
doubles throughput and is where most of the speed comes from: 12.5 t/s without
it, 26.5 with.

---

## Method

```bash
llama-server \
  --model /path/to/Qwen3.8-27B-Q4_K_M.gguf \
  --alias qwen3.8-27b \
  --host 0.0.0.0 --port 8082 \
  --ctx-size 131072 \
  --n-gpu-layers 999999 \
  --parallel 1 \
  --threads 12 \
  --batch-size 512 --ubatch-size 512 \
  --flash-attn on \
  --cache-type-k f16 --cache-type-v f16 \
  --kv-unified \
  --no-mmap \
  --jinja \
  --reasoning off \
  --spec-type draft-mtp \
  --spec-draft-n-max 4 \
  --spec-draft-p-min 0.2
```

`qwen38-serve` in this repo is this command plus a CPU power-profile guard.

### Before you start it

```bash
powerprofilesctl set performance
```

The BIOS performance setting does not survive a reboot on this box, and
`power-profiles-daemon` owns the governor and EPP under `amd_pstate` active
mode — so setting `scaling_governor` or using `cpupower` directly gets silently
overridden. Go through `powerprofilesctl`. `qwen38-serve` does this for you, and
only prompts for sudo when the profile isn't already `performance`.

---

## Why each flag

| Flag | Why |
|---|---|
| `--spec-type draft-mtp` | Uses the model's built-in MTP head. The single biggest win: ~12.5 → ~26.5 t/s. |
| `--spec-draft-n-max 4` | Draft depth. 3 and 4 measure identically (26.37 vs 26.46); either is fine. **Do not go to 6+** — see the trap below. |
| `--spec-draft-p-min 0.2` | Draft acceptance threshold. Throughput climbs as this falls — 0.95→19.6, 0.75→21.8, 0.4→23.8 — and plateaus at ≤0.3. Anywhere on the plateau works. |
| `--reasoning off` | Template defaults to `reasoning_effort: xhigh`, which burns a lot of tokens before answering. Clients can override per request with `chat_template_kwargs`. |
| `--ctx-size 131072` | Context is free: 262144 decodes identically to 40960 (18.68 vs 18.69) with flash attention on. It costs ~16 GB extra GTT, which is the only reason not to max it. |
| `--flash-attn on` | Required for context size to be free. |
| `--jinja` | Needed for the chat template, which the MTP head measurably prefers. |
| `--no-mmap` | Weights held as anonymous memory rather than page cache. |

Batch/ubatch size, thread count, KV cache type, and RADV environment variables
all landed within noise. Decode is bandwidth-bound, so MTP acceptance rate is
effectively the only lever. Don't spend time re-sweeping them.

---

## Expected numbers

Warm, thinking off, natural stopping, GPU otherwise idle:

| Prompt family | decode t/s | draft acceptance |
|---|---:|---:|
| prose | 23.13 | 0.57 |
| code | 29.53 | 0.80 |
| json | 26.76 | 0.70 |
| **mean** | **26.47** | |

Code is fastest because it is the most predictable text, so the draft head lands
more tokens. Expect real workloads to move ±20% by content type.

Memory: 33.9 GB of GTT at 262144 context, 24.9 GB at 131072.

### Two things that will look like problems and aren't

**The first request is ~3× slow.** Vulkan JITs its shaders on first use.
Discard it.

**Long prompts look terrible on wall clock.** Decode holds up as context grows
(22.4 t/s at 0 ctx, 19.9 at 26k), but prefill only runs 240–300 t/s — so 26k of
history is about **109 seconds to first token**. Measured as generated ÷ total
wall clock, a cold long prompt reads 8–16 t/s while decode is genuinely 22.
Prompt caching works correctly here (including multi-turn and this model's
hybrid linear attention), so this hits the first turn only.

---

## Verifying you got it right

```bash
curl -s localhost:8082/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"Write a Python LRU cache with docstrings."}],
       "max_tokens":512,"temperature":0.7,"top_p":0.8,"top_k":20}' \
  | python3 -c "import json,sys; d=json.load(sys.stdin); print(d['timings']['predicted_per_second'])"
```

Second call onwards should read high-20s on a code prompt.

**Read the output, not just the number.** At draft depths of 6 and above this
setup reports a reproducible ~35 t/s while emitting `"1. 1. 1. ..."` — the draft
head predicts its own repetition perfectly. It reproduces across fresh server
instances, so consistency proves nothing. Guard automatically by measuring the
fraction of distinct 30-character windows in the output and rejecting below 0.5
(degenerate scores 0.004–0.036; healthy 0.92+). `qwen38-bench` does this.

---

## When to use the 8-bit instead

The [8-bit](qwen3.8-27b-8bit-strix-halo-recipe.md) costs you 43% of your
throughput — 15.20 t/s against 26.47 — because it is a 1.87× larger file on a
bandwidth-bound box. Nothing about the speculative-decoding setup changes; draft
acceptance is within 0.02 on every family.

That is the whole trade: same config, same acceptance, 57% of the speed, for
whatever 8-bit weights are worth to your workload. There is no third option
where the 8-bit runs fast.
