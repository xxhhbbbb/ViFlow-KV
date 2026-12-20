# ViFlow-KV

**ViFlow-KV: Visual-Flow Guided KV Eviction For Multimodal Reasoning**

**Code release** · We will release the official implementation and evaluation scripts in this repository.

## Overview

As multimodal models reason, they can revisit visual evidence through earlier descriptions of the image. ViFlow-KV uses this observation to compress the KV cache while preserving access to both visual states and the text that carries their information.

![ViFlow-KV overview showing per-head budget allocation and the use of recent and visual-anchor queries to score cached states.](overview.png)

ViFlow-KV makes two decisions at each eviction step.

- **How much to retain.** Evolving Modality-Demand Allocation (EMDA) adjusts each KV head’s budget split between visual and textual states as reasoning progresses.
- **Which states to retain.** Visual-Anchor Importance Estimation (VAIE) combines recent queries with queries that attend strongly to the image to score historical states.

## Results

### Reasoning across six benchmarks

With **2,048 tokens per KV head**, ViFlow-KV retains **98.36%** of the FullKV average score on Qwen3-VL-4B-Thinking. At 512 tokens per head, it improves on R-KV by **5.04 points**.

| Tokens per KV head | SnapKV | R-KV | Ada-RKV | ViFlow-KV | ViFlow-KV / FullKV |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 256 | 36.04 | 36.57 | 36.68 | **41.46** | 67.86% |
| 512 | 45.12 | 45.92 | 45.11 | **50.96** | 83.40% |
| 1,024 | 52.54 | 51.96 | 53.09 | **55.72** | 91.19% |
| 2,048 | 57.09 | 57.05 | 57.54 | **60.10** | 98.36% |

Scores are averages across MMStar, MathVista, CharXiv RQ, MMVet, MMMU, and MMr-Life. FullKV scores **61.10** with the full cache (Table 1).

### Long-horizon generation

For a prompt with 4K visual tokens and 512 text tokens followed by 16K generated tokens, ViFlow-KV delivers **1.75×** the throughput of FullKV at the same batch size. The smaller cache also allows a larger batch, increasing throughput to **3.74×** that of FullKV.

| Method | Batch size | Throughput (tokens/s) | Speedup |
| --- | ---: | ---: | ---: |
| FullKV | 21 | 574.9 | 1.00× |
| ViFlow-KV · matched batch | 21 | 1,007.8 | 1.75× |
| ViFlow-KV · maximum batch | 127 | **2,152.3** | **3.74×** |

Both ViFlow-KV runs use 2,048 tokens per KV head. Throughput includes eviction overhead. The FullKV baseline uses its maximum supported batch size (Table 2).
