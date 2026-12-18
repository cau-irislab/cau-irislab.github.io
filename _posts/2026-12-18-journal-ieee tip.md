---
layout: post
title: "Our paper accepted to IEEE Trans. Image Processing (TIP) (JCR Top 2.2%)"
date: 2026-12-18
---

Congratualtions! 

Our paper has been accepted to the **IEEE Trans. Image Processing (TIP)** *(JCR Top 2.2%, Impact Factor: 15.3)* </a>

- **Title**: Language-Guided Scene Text Segmentation via Hierarchical Text Context Reasoning and Implicit Glyph Refinement

- **Authors**: Ho Jun Kim and Hak Gu Kim

- **Abstract**: Scene text segmentation remains challenging due to highly diverse text appearances, complex backgrounds, and the lack of explicit modeling of text-specific context and geometry.
Existing approaches often struggle with highly stylized text, ambiguous boundaries, or visually similar background patterns, as they rely primarily on visual cues without structured reasoning about text context.
To address these limitations, in this work, we introduce *LaTeX-Seg*, a novel language-guided scene text segmentation framework that integrates hierarchical text context reasoning (HTCR) with implicit glyph refinement (IGR).
Our *LaTeX-Seg* queries a multimodal LLM (MLLM) using structured prompts to obtain complementary information about text location, visual style, and semantics, which is progressively aligned with multi-scale visual features.
In addition, a glyph distance field (GDF) explicitly encodes boundary geometry and guides IGR to recover fine-grained text structures.
Extensive experiments demonstrate that our method achieves the highest FgIoU and BoundaryIoU on multiple benchmarks. 
It also performs favorably on the multilingual MLT_S benchmark and is resilient to individual incorrect cues, while performance degrades when all cues are simultaneously corrupted.
Our code is available at <a href="https://github.com/khojun611/latex-seg">[https://github.com/khojun611/latex-seg]</a>.