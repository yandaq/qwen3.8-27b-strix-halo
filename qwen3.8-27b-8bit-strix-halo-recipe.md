# Recipe: Qwen3.8-27B 8-bit on Strix Halo

**Result: 15.20 t/s** (prose 13.2, code 17.1, json 15.3), 128k context, on a
GMKtec EVO-X2 / Ryzen AI Max+ 395.

That is **57% of the [4-bit's](qwen3.8-27b-4bit-strix-halo-recipe.md) 26.47
t/s**, and the gap is pure memory bandwidth — not a misconfiguration. Read
[Why it's slower](#why-its-slower-and-why-you-cant-fix-it) before assuming there
is speed to recover here.

---

## Ingredients

**Model** — `unsloth/Qwen3.8-27B-GGUF`, file `Qwen3.8-27B-UD-Q8_K_XL.gguf`
(31.45 GB, 9.21 bits/param).

> This file reports its ftype as `Q4_K - Medium` in `/v1/models`. That is the
> header label unsloth stamped on the mixed UD build, not evidence the wrong
> file loaded. Check the 31.45 GB size instead.

**Backend** — llama.cpp built with **Vulkan**, not ROCm, for the same
model-specific reason as the 4-bit: raw decode ties because both saturate
bandwidth, but Vulkan is ~29% ahead on speculative verification. This reverses
on other models on the same box — benchmark both per model.

**The MTP head** — the 8-bit build carries the same
`qwen35.nextn_predict_layers` metadata as the 4-bit, so speculative decoding
works identically. Measured acceptance is within 0.02 of the 4-bit on every
prompt family.

---

## Method

```bash
llama-server \
  --model /path/to/Qwen3.8-27B-UD-Q8_K_XL.gguf \
  --alias qwen3.8-27b-8bit \
  --host 0.0.0.0 --port 8083 \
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

Identical to the 4-bit recipe apart from the model, port and alias — see
[that page](qwen3.8-27b-4bit-strix-halo-recipe.md#why-each-flag) for what each
flag buys. `qwen38-8bit-serve` in this repo is this command plus the CPU
power-profile guard:

```bash
powerprofilesctl set performance   # does not survive a reboot on this box
```

---

## Expected numbers

Warm, thinking off, natural stopping, GPU otherwise idle:

| Prompt family | 8-bit t/s | 4-bit t/s | 8-bit acceptance | 4-bit acceptance |
|---|---:|---:|---:|---:|
| prose | 13.20 | 23.13 | 0.55 | 0.57 |
| code | 17.05 | 29.53 | 0.78 | 0.80 |
| json | 15.34 | 26.76 | 0.68 | 0.70 |
| **mean** | **15.20** | **26.47** | | |

Memory: 48.0 GB of GTT at 262144 context, 40.2 GB at 131072.

Code is the fastest family on both quants because it is the most predictable
text, so the draft head lands more of its guesses.

---

## Why it's slower, and why you can't fix it

The file is **1.87× larger** than the 4-bit (31.45 GB vs 16.80 GB). Decode on
this box is memory-bandwidth-bound — ~239 GB/s measured read against a 256 GB/s
theoretical ceiling — so throughput should scale as **1/1.87 = 53.4%** of the
4-bit. Measured: **57.4%**, marginally *better* than the naive prediction.

The acceptance-rate column above is the other half of the proof. If speculative
decoding were working less well at 8-bit, acceptance would drop. It doesn't —
it's within 0.02 on all three families. The MTP head is doing exactly the same
job; each accepted token simply costs 1.87× the memory traffic.

**Practical consequence: there is no tuning win hiding in the spec settings for
this quant.** Draft depth, p-min, batch sizes, thread count, KV cache type — all
of these were swept on the 4-bit and landed within noise, and the acceptance
parity means those conclusions carry over. If you want this faster, you need a
smaller file, not better flags.

---

## Running it alongside the 4-bit

Both quants fit in memory simultaneously on a 128 GB box:

```
Q4 @128k ctx  24.9 GB  +  Q8 @128k ctx  40.2 GB
= 65.1 GB of 104 GB GTT, 72 GB of 121 GB RAM
```

Run `qwen38-serve` (8082) and `qwen38-8bit-serve` (8083) together and each
endpoint serves its own quant. **An idle resident model costs the other one
nothing** — the 4-bit still measures 19–22 t/s with the 8-bit loaded beside it.

**But do not send requests to both at once.** They contend for the single iGPU
and each collapses to about 7 t/s — slower in total than queueing the same work
on one server. This is a one-GPU box; parallelism across the two endpoints is a
loss, not a win.

If you would rather have both quants behind a **single** endpoint that loads
them on demand, llama.cpp's router mode does that — see
[`qwen38-serve-router`](qwen38-serve-router) and the [README](README.md#router-mode).

---

## Verifying you got it right

```bash
curl -s localhost:8083/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"Write a Python LRU cache with docstrings."}],
       "max_tokens":512,"temperature":0.7,"top_p":0.8,"top_k":20}' \
  | python3 -c "import json,sys; d=json.load(sys.stdin); print(d['timings']['predicted_per_second'])"
```

Second call onwards should read around 17 on a code prompt. Two caveats:

**Discard the first request.** Vulkan JITs its shaders on first use and a cold
run reads about a third of warm speed. Benchmarking that one is how you conclude
the 8-bit does 5 t/s.

**Read the output, not just the number.** At draft depths of 6 and above this
setup reports a reproducible ~35 t/s while emitting `"1. 1. 1. ..."` that the
draft head predicts perfectly — and it reproduces across fresh server instances,
so consistency proves nothing. At the `--spec-draft-n-max 4` above, output is
clean (distinct-30-char-window fraction 0.92–0.97). `qwen38-bench` checks this
automatically and discards degenerate runs.
