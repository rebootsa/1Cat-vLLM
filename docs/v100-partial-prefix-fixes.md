# Partial prefix cache fixes for long chats on a single V100 (branch `v100-partial-prefix-fixes`)

This branch is based on 1Cat-vLLM **v1.6.0** (`d02a050666`). It adds opt-in fixes for a regression where follow-up turns of long chats no longer reuse the partial prefix cache. Details are in upstream issue [#1726](https://github.com/1CatAI/1Cat-vLLM/issues/1726).

All switches are environment variables. When they are unset, behaviour is identical to v1.6.0.

| Variable | Effect |
|---|---|
| `PFX_NO_PIN=1` | Partial-prefix entries no longer pin their full-block parents, which was the 1.5.3 behaviour. Parents are still re-validated at lookup time. |
| `PFX_LRU=1` | The partial-prefix cache evicts in plain LRU order instead of "never-hit entries first". |
| `PFX_KEEP_PROMPT_END=1` | The prompt-end boundary is snapshotted even when a decode checkpoint is expected, so a re-sent identical prompt (regenerate/retry) hits. |
| `PFXDBG=1` | Diagnostic INFO logs with the `PFXDBG` prefix: GPU hit, partial hit, boundaries, chunk stops, snapshot queue/insert/skip, and offload hits. |

Recommended for single-GPU hybrid (GDN) models with large `--block-size`:

```bash
export PFX_NO_PIN=1 PFX_LRU=1 PFX_KEEP_PROMPT_END=1
```

## Why

On a 32 GB V100 with `--block-size 4096`, the KV pool has only 52 blocks, so the partial-prefix budget (25% of the pool) is 16 blocks. Since 1.6.0, every partial entry also pins and counts all of its full-block parents. One entry for a ~58K-token chat holds about 14 parents plus 4 copies, which already exceeds the whole budget. Each new snapshot therefore evicts the previous one. In particular, the decode checkpoint evicts the prompt-end snapshot, and the next turn recomputes everything after the last full block.

## Results

Qwen3.8-27B NVFP4 (ModelOpt) + MTP4, fp8 KV, 147K context, `--max-num-seqs 2`, CPU offload 12 GiB, 58.6K-token chat:

| | repeat same prompt | turn 2 |
|---|---|---|
| 1.5.3 | 0.59 s | 0.93 s |
| 1.6.0 | 8.0 s | 7.9 s |
| 1.6.0 + `PFX_NO_PIN` + `PFX_KEEP_PROMPT_END` | **0.29 s** | **0.39 s** |
| 1.6.0 + `PFX_NO_PIN` + `PFX_LRU` (second chat after a first one) | 8.0 s* | **1.03 s** |

\* Without `PFX_KEEP_PROMPT_END` an identical re-sent prompt cannot hit; this is expected.

Decode throughput is unchanged: 2 concurrent requests reach 145 tok/s aggregate, versus 95 tok/s on 1.5.3.

## Known open item

The third turn of a chat still takes about 3 s to first token, even though only about 80 tokens are recomputed. This is not caused by these switches and is being investigated.
