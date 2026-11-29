---
layout: post
title: "Our paper accepted to IEEE Signal Processing Letters"
date: 2026-11-13
---

Congratualtions! 

Our paper has been accepted to the **IEEE Signal Processing Letters (SPL)** (Impact Factor: 3.9)
<!-- <a href="https://ieeexplore.ieee.org/document/11320277">[LINK]</a> -->

- **Title**: Deformation-Aware Mesh Refinement for Robust Automatic Rigging

- **Authors**: Hyun Wook Kim, Sanglim Han, and Hak Gu Kim

- **Abstract**: Duplicate vertices in rigged 3D assets can receive inconsistent predicted skinning weights and separate during deformation, producing visible seam opening and exposing back-facing triangles. Conventional mesh repair methods modify geometry without accounting for the coupled relationship between mesh vertices and skinning weights, which can alter local surface structures or introduce inconsistent deformation. We propose a deformation-aware mesh refinement method that resolves duplicate vertices while preserving the original geometry, skeleton, and distinct surface structures. The method groups vertices at identical positions, partitions them according to surface orientation, consolidates their skinning weights using density-weighted fusion, and removes degenerate and same-oriented duplicate faces generated during vertex merging. Experiments on RigNetv1 and AXL 2.0 show that the proposed method achieves the highest face preservation ratio and the lowest geometric deviation among the evaluated refinement methods while substantially reducing non-manifold edges. These results demonstrate that deformation-aware refinement provides a reliable alternative to geometry-only mesh repair for character auto-rigging.