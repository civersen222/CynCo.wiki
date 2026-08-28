# Model Serving

What we run and why, with the numbers that were actually measured. Authoritative sources: `engine/llama/processManager.ts` (the flags and their comments), `benchmark/true/results/` (the probes), `docs/serving/rtx-5090-qwen3.6-27b.md` (the previous default's full tuning recipe).

## Current default: Qwen3.8-27B NVFP4 + MTP

- **File:** `Qwen3.8-27B-NVFP4-MTP-VERY-HIGH.gguf` (19.7 GB on disk)
- **Hardware:** RTX 5090 (32 GB)
- **Speculative decoding:** `--spec-type ngram-mod,draft-mtp --spec-draft-n-max 3`
- **Measured generation (2026-08-28, single stream, llama-server's own timings):** 94.9 tok/s prose, 101.1 code, 119.3 repetitive JSON — speculative acceptance drives the spread. Range: **94–119 tok/s**.
- **Streamed tool calls:** 16/16 PASS, zero drops (`benchmark/true/results/streamtoolcall-*.summary.txt`)
- **Context:** trained for 262144; the engine defaults to **131072** (~2.5 GB f16 KV). It was doubled from 65536 because at 65536 the engine compacted once every ~9 turns on long missions.

Launch:

```bash
LOCALCODE_PROVIDER=llama-cpp \
  LOCALCODE_MODEL_PATH=~/.cynco/models/qwen3.8-27b-nvfp4/Qwen3.8-27B-NVFP4-MTP-VERY-HIGH.gguf \
  LOCALCODE_SPEC_TYPE=ngram-mod,draft-mtp \
  LOCALCODE_SPEC_DRAFT_N=3 \
  bun engine/main.ts
```

## Template gotchas (both cost real sessions)

1. **NVFP4 community GGUFs can embed a strict Jinja template** that raises on mid-conversation system messages — which CynCo injects (index chunks, project state). Point the profile at a known-good template: `runtime.chat_template_file`.
2. **Qwen3.8's template reads `reasoning_effort`** (`low | medium | xhigh`) **and `preserve_thinking`** from `--chat-template-kwargs` (profile key `chat_template_kwargs`; the engine forwards it, other models ignore unknown keys).
3. **Qwen3.8's template raises `No user query found in messages.`** — a hard 400 — on any prompt without a user message. The engine's compaction anchors recent user messages verbatim partly for this reason (regression-tested).

## Hybrid-model checkpoints

Qwen3.6/3.8 are hybrid Gated DeltaNet models: prefix-cache rollback needs **context checkpoints**, and a checkpoint's host-RAM cost is *affine* in the tokens it covers — measured `149.64 MiB + 4.02 KiB/token` (fixed part = the recurrent state, growing part = the attention KV slice). `LOCALCODE_CACHE_RAM` is derived from `LOCALCODE_CTX_CHECKPOINTS` × that formula so the budget always holds one complete conversation's checkpoints; pinning one without the other re-creates failure F91 by hand.

Warm turns measured live at 45K context: ~0.998 prefix reuse, prefilling only the ~500–900 genuinely new tokens (~0.6–0.9 s) instead of reprocessing the full prompt (~17 s).

## Measurement honesty

Every turn's cost goes to the `measurements` table from the server's own `timings` — `prompt_n` (tokens actually evaluated), not `prompt_tokens` (whole-prompt size); conflating them makes a cached 60K prefix look identical to a cold one. A turn with no server timings is stored `NULL`, not zero: unmeasured, not free.
