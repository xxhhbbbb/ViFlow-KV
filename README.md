# ViFlow-KV

**ViFlow-KV: Visual-Flow Guided KV Eviction For Multimodal Reasoning**

[![arXiv:2612.33367](https://img.shields.io/badge/arXiv-2612.33367-b31b1b.svg)](https://arxiv.org/pdf/2612.33367)

## Release checklist

- [ ] Release the ViFlow-KV implementation, including EMDA and VAIE.
- [ ] Release scripts to reproduce the visual attention and textual carrier analyses in Section 2 (Figures 1–3).
- [ ] Document the tested environment and installation steps.

## Overview

As multimodal models reason, they can revisit visual evidence through earlier descriptions of the image. ViFlow-KV uses this observation to compress the KV cache while preserving access to both visual states and the text that carries their information.

![ViFlow-KV overview showing per-head budget allocation and the use of recent and visual-anchor queries to score cached states.](overview.png)

ViFlow-KV makes two decisions at each eviction step.

- **How much to retain.** Evolving Modality-Demand Allocation (EMDA) adjusts each KV head’s budget split between visual and textual states as reasoning progresses.
- **Which states to retain.** Visual-Anchor Importance Estimation (VAIE) combines recent queries with queries that attend strongly to the image to score historical states.

## Results

### Reasoning across six benchmarks

With **2,048 tokens per KV head**, ViFlow-KV retains **98.36%** of the FullKV average score on Qwen3-VL-4B-Thinking. At 512 tokens per head, it improves on R-KV by **5.04 points** and TriAttention by **4.30 points**.

| Budget / head | SnapKV | R-KV | Ada-RKV | LazyEviction | TriAttention | ViFlow-KV | Recovery |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 256 | 36.04 | 36.57 | 36.68 | 36.21 | 38.05 | **41.46** | 67.86% |
| 512 | 45.12 | 45.92 | 45.11 | 43.66 | 46.66 | **50.96** | 83.40% |
| 1,024 | 52.54 | 51.96 | 53.09 | 51.64 | 53.41 | **55.72** | 91.19% |
| 2,048 | 57.09 | 57.05 | 57.54 | 57.87 | 57.75 | **60.10** | 98.36% |

Scores are averages across MMStar, MathVista, CharXiv RQ, MMVet, MMMU, and MMr-Life. Recovery is the ViFlow-KV average divided by the FullKV average (**61.10**). LazyEviction and TriAttention come from Appendix Table 6. The remaining results come from Table 1.

<details>
<summary>View scores for each benchmark</summary>

| Method | MMStar | MathVista | CharXiv RQ | MMVet | MMMU | MMr-Life | Avg. | Recovery |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| FullKV | 70.80 | 78.80 | 53.80 | 65.78 | 65.22 | 32.20 | 61.10 | 100.00% |
| **256 tokens/head** |  |  |  |  |  |  |  |  |
| SnapKV | 52.40 | 48.30 | 23.20 | 51.93 | 31.11 | 9.27 | 36.04 | 58.99% |
| R-KV | 52.60 | 51.60 | 26.90 | 50.23 | 29.33 | 8.78 | 36.57 | 59.85% |
| Ada-RKV | 52.30 | 51.10 | 24.70 | 50.60 | 28.22 | 13.17 | 36.68 | 60.03% |
| LazyEviction | 53.07 | 46.70 | 22.70 | 53.58 | 30.00 | 11.22 | 36.21 | 59.27% |
| TriAttention | 51.60 | 49.60 | 25.40 | 54.22 | 30.89 | 16.59 | 38.05 | 62.27% |
| **ViFlow-KV** | **55.47** | **55.40** | **28.80** | **54.68** | **32.44** | **21.95** | **41.46** | **67.86%** |
| **512 tokens/head** |  |  |  |  |  |  |  |  |
| SnapKV | 59.53 | 60.50 | 34.70 | 59.27 | 39.67 | 17.07 | 45.12 | 73.85% |
| R-KV | 59.20 | 62.20 | 34.80 | 57.43 | 40.89 | 20.98 | 45.92 | 75.16% |
| Ada-RKV | 60.27 | 62.00 | 33.90 | 54.86 | 41.11 | 18.54 | 45.11 | 73.83% |
| LazyEviction | 59.60 | 58.50 | 31.70 | 58.81 | 38.22 | 15.12 | 43.66 | 71.45% |
| TriAttention | 59.67 | 58.40 | 32.30 | 61.10 | 41.67 | 26.83 | 46.66 | 76.37% |
| **ViFlow-KV** | **63.93** | **66.60** | **40.20** | **62.89** | **46.78** | **25.37** | **50.96** | **83.40%** |
| **1,024 tokens/head** |  |  |  |  |  |  |  |  |
| SnapKV | 65.13 | 68.20 | 44.00 | 63.72 | 47.33 | 26.83 | 52.54 | 85.99% |
| R-KV | 65.80 | 68.90 | 43.60 | 61.06 | 50.44 | 21.95 | 51.96 | 85.04% |
| Ada-RKV | 66.33 | 71.20 | 44.50 | 60.96 | 52.11 | 23.41 | 53.09 | 86.89% |
| LazyEviction | 66.87 | 70.20 | 44.40 | 60.32 | 48.56 | 19.51 | 51.64 | 84.52% |
| TriAttention | 67.33 | 70.60 | 43.80 | 61.79 | 51.11 | 25.85 | 53.41 | 87.42% |
| **ViFlow-KV** | **67.87** | **73.40** | **45.80** | **64.54** | **54.89** | **27.80** | **55.72** | **91.19%** |
| **2,048 tokens/head** |  |  |  |  |  |  |  |  |
| SnapKV | 69.87 | 74.10 | 51.40 | 63.89 | 56.44 | 26.83 | 57.09 | 93.44% |
| R-KV | 70.67 | 76.00 | 50.70 | 61.10 | 61.37 | 22.44 | 57.05 | 93.37% |
| Ada-RKV | 70.47 | 75.80 | 51.80 | 61.79 | 61.00 | 24.39 | 57.54 | 94.17% |
| LazyEviction | 70.33 | 76.70 | 50.30 | 63.53 | 58.56 | 27.80 | 57.87 | 94.71% |
| TriAttention | 70.47 | 75.80 | 49.50 | 63.49 | 60.89 | 26.34 | 57.75 | 94.52% |
| **ViFlow-KV** | **71.47** | **78.00** | **53.30** | **64.50** | **62.11** | **31.22** | **60.10** | **98.36%** |

</details>

### Long-horizon generation

For a prompt with 4K visual tokens and 512 text tokens followed by 16K generated tokens, ViFlow-KV delivers **1.75×** the throughput of FullKV at the same batch size. The smaller cache also allows a larger batch, increasing throughput to **3.74×** that of FullKV.

| Method | Batch size | Throughput (tokens/s) | Speedup |
| --- | ---: | ---: | ---: |
| FullKV | 21 | 574.9 | 1.00× |
| ViFlow-KV · matched batch | 21 | 1,007.8 | 1.75× |
| ViFlow-KV · maximum batch | 127 | **2,152.3** | **3.74×** |

Both ViFlow-KV runs use 2,048 tokens per KV head. Throughput includes eviction overhead. The FullKV baseline uses its maximum supported batch size (Table 2).

## Citation

If you use ViFlow-KV in your research, please cite our [paper](https://arxiv.org/abs/2612.33367).

```bibtex
@misc{xu2026viflowkvvisualflowguidedkv,
  title         = {{ViFlow-KV}: Visual-Flow Guided {KV} Eviction For Multimodal Reasoning},
  author        = {Hengbo Xu and Shengjie Jin and Yujie Guo and Tiancheng Xing and Zhiwu Lu},
  year          = {2026},
  eprint        = {2612.33367},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2612.33367}
}
```

## License

This repository is licensed under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE).
