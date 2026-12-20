# ViFlow-KV

**ViFlow-KV: Visual-Flow Guided KV Eviction For Multimodal Reasoning**

Hengbo Xu · Shengjie Jin · Yujie Guo · Tiancheng Xing · Zhiwu Lu  
Renmin University of China

**Code release** · We will release the official implementation and evaluation scripts in this repository.

## Overview

As multimodal models reason, they can revisit visual evidence through earlier descriptions of the image. ViFlow-KV uses this observation to compress the KV cache while preserving access to both visual states and the text that carries their information.

![ViFlow-KV overview showing per-head budget allocation and the use of recent and visual-anchor queries to score cached states.](overview.png)

ViFlow-KV makes two decisions at each eviction step.

- **How much to retain.** Evolving Modality-Demand Allocation (EMDA) adjusts each KV head’s budget split between visual and textual states as reasoning progresses.
- **Which states to retain.** Visual-Anchor Importance Estimation (VAIE) combines recent queries with queries that attend strongly to the image to score historical states.
