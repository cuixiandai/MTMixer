## MTMixer: A Hybrid Mamba-Transformer Architecture for Multimodal Remote Sensing Image Classification

## Abstract

Accurate classification of multimodal remote-sensing imagery is critical for land-cover mapping. While Vision Transformers excel at global-context modeling, their quadratic cost hinders high-resolution fusion of hyperspectral, LiDAR and SAR data; Mamba achieves linear complexity yet its unidirectional scan limits spatial context integration. To overcome these drawbacks, we propose MTMixer—a unified encoder–decoder network that integrates Mamba and Transformer for joint spectro-spatial-elevation feature learning. At its core, the lightweight Mamba-Transformer Mixer module interleaves selective state-space blocks with self-attention layers: Mamba captures long-range dependencies across the entire multimodal sequence at linear cost, while the Transformer refines local semantics; the symmetric encoder–decoder progressively halves and then bilinearly upsamples resolution with skip connections to recover fine-grained boundaries. A modality-agnostic alignment layer first projects heterogeneous inputs into a shared latent space, enabling seamless fusion. Extensive experiments on the multimodal Muufl, Houston University and Augsburg datasets, together with cross-domain evaluations on Indian Pines (HSI) and Flevoland (PolSAR), show that MTMixer surpasses state-of-the-art CNN, Transformer and Mamba baselines, achieving overall accuracies of 96.36 %, 99.73 % and 97.31 % on the three multimodal benchmarks and demonstrating strong transferability across diverse remote-sensing tasks.

## Requirements:

- Python 3.7
- PyTorch >= 1.12.1

## Usage:

python main.py

