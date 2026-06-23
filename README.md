# MoSE: Mixture-of-Scale-Experts for Medical Image Restoration


## Status: 
Code and dataset are currently being organized and undergoing internal approval for open-source release.

## Overview

Medical image restoration (MedIR) is essential for improving image quality and supporting accurate clinical diagnosis. However, diverse degradation patterns across different medical modalities (e.g., MRI, CT, PET, endoscopic imaging) make unified restoration challenging.

We propose MoSE (Mixture-of-Scale-Experts), a novel sparse expert framework for medical image restoration. Unlike conventional Mixture-of-Experts (MoE) methods with homogeneous experts, MoSE introduces scale-heterogeneous experts with different receptive fields to better model diverse anatomical structures and degradation patterns.

Our framework dynamically routes each input to the most suitable expert and leverages:

* Scale-aware heterogeneous experts
* Orientation–Contrast Guided (OCG) Filter
* Anatomical Texture-Level Similarity (ATLS) metric

MoSE achieves superior restoration quality while maintaining high inference efficiency.
