<h1 align="center"> 🔎 Locate, Steer, and Improve: A Practical Survey of Actionable Mechanistic Interpretability in Large Language Models </h1>

<div align="center">

[![PDF](https://img.shields.io/badge/PDF-Download-red?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://arxiv.org/pdf/2601.14004) [![Status](https://img.shields.io/badge/STATUS-Active-brightgreen?style=for-the-badge)]() [![arXiv](https://img.shields.io/badge/arXiv-2601.14004v1-b31b1b?style=for-the-badge)](https://arxiv.org/abs/2601.14004)

[![Curated Paper List](https://img.shields.io/badge/Curated_Paper_List-421_papers-2a9d8f?style=for-the-badge)](https://rattlesnakey.github.io/Awesome-Actionable-MI-Survey/) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![GitHub stars](https://img.shields.io/github/stars/rattlesnakey/Awesome-Actionable-MI-Survey?style=social)](https://github.com/rattlesnakey/Awesome-Actionable-MI-Survey/stargazers)

</div>

> We will continue to update this repository.

If you enjoy or benefit from the project, a star ⭐ on GitHub would be greatly appreciated and will help you stay informed about future updates.


## 📖 Table of Contents
- [Overview](#-overview)
- [Latest News](#-latest-news)
- [Taxonomy & Legends](#-taxonomy--legends)
- [Paper List](#-paper-list)
  - [1. Improve Alignment](#1-improve-alignment)
    - [Safety and Reliability](#safety-and-reliability)
    - [Fairness and Bias](#fairness-and-bias)
    - [Persona and Role](#persona-and-role)
  - [2. Improve Capability](#2-improve-capability)
    - [Multilingualism](#multilingualism)
    - [Knowledge Management](#knowledge-management)
    - [Logic and Reasoning](#logic-and-reasoning)
  - [3. Improve Efficiency](#3-improve-efficiency)
    - [Efficient Training](#efficient-training)
    - [Efficient Inference](#efficient-inference)
- [Citation](#-citation)
- [Contact](#-contact)

## 📖 Overview
> **A systematic survey on how to locate interpretable objects, steer model behaviors, and improve LLMs (Alignment, Capability, Efficiency) via Mechanistic Interpretability.**

![Overview Figure](assets/overview_figure.png)

*Note: The figure illustrates our framework: **Locate** (Identifying internal objects), **Steer** (Manipulating behaviors), and **Improve** (Downstream applications).*

Mechanistic Interpretability (MI) has evolved from merely observing model internals to actively intervening in them. This repository maintains a curated list of papers reviewed in our survey, focusing on **Actionable MI**.

## 🔥 Latest News
- **[2026-12-16]** We have added **189 new papers** to the paper list, bringing the curated collection to **421 papers**! The additions span safety & reliability, reasoning, knowledge management, multilingualism, efficiency, and more. 🎉
- **[2026-12-16]** We launched an interactive paper explorer website: [**rattlesnakey.github.io/Awesome-Actionable-MI-Survey**](https://rattlesnakey.github.io/Awesome-Actionable-MI-Survey/) — search, filter and browse all papers by application, object, localizing method, and steering method. 🌐
- **[2026-03-28]** We have significantly updated our paper list with **18 new papers**! These additions cover the latest advancements in reasoning steering, knowledge editing, efficient inference, and more. 🚀
- **[2026-1-21]** Our paper is available on arXiv! Check it out [here](https://arxiv.org/abs/2601.14004).
- **[2026-1-20]** This repository is created to track the latest progress in Actionable MI.

## 🏷 Taxonomy & Legends

To help navigate the paper list, we use the following abbreviations for Objects, Localizing Methods, and Steering Methods:

### Interpretable Objects

The core interpretable objects in our survey are shown below:

<div align="center">
  <img src="assets/notation.png" width="600">
</div>


### Localizing Methods (How to find it?)
- **Magnitude Analysis**: Weights or activation magnitude analysis, training-free but
data-dependent
- **Causal Attribution**: Patching and ablation
- **Gradient Detection**: Data-dependent and incurs extra compute
- **Probing**: Supervised property decoding
- **Vocab Projection**: Logit Lens, direct semantic mapping
- **Circuit Discovery**: Causal subnetwork identification

### Steering Methods (How to control it?)
- **Amplitude Manipulation**: Scaling and replace
- **Targeted Optimization**: Weight editing, targeted fine-tuning
- **Vector Arithmetic**: Steering via feature and task vectors

---

## 📑 Paper List
> For studies employing multiple objects or localizing/steering methods, we annotate the primary tag.

### 1. Improve Alignment

#### Safety and Reliability
| Paper | Object | Localizing Method | Steering Method | Venue | Year | Link |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| **Safety Layers in Aligned Large Language Models: The Key to LLM Security** | Residual Stream | Causal Attribution | Targeted Optimization | ICLR | 2025 | [Link](https://openreview.net/forum?id=kUH1yPMAn7) |
| **Refusal in Language Models Is Mediated by a Single Direction** | Residual Stream | Causal Attribution | Vector Arithmetic | NeurIPS | 2024 | [Link](https://openreview.net/forum?id=pH3XAQME6c) |
| **LLMs Encode Harmfulness and Refusal Separately** | Residual Stream | Causal Attribution | Vector Arithmetic | NeurIPS | 2025 | [Link](https://openreview.net/forum?id=zLkpt30ngy) |
| **To Steer or Not to Steer? Mechanistic Error Reduction with Abstention for Language Models** | Residual Stream | Probing | Vector Arithmetic | ICML | 2025 | [Link](https://arxiv.org/abs/2510.13290) |
| **Refusal Falls off a Cliff: How Safety Alignment Fails in Reasoning?** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2025 | [Link](https://arxiv.org/abs/2510.06036) |
| **Spurious Rewards Paradox: Mechanistically Understanding How RLVR Activates Memorization Shortcuts in LLMs** | Residual Stream | Vocab Projection | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2601.11061) |
| **A Mechanistic Understanding of Alignment Algorithms: A Case Study on DPO and Toxicity** | Residual Stream | Probing | Targeted Optimization | ICML | 2024 | [Link](https://proceedings.mlr.press/v235/lee24a.html) |
| **Understanding Jailbreak Success: A Study of Latent Space Dynamics in Large Language Models** | Residual Stream | Causal Attribution | Vector Arithmetic | ArXiv | 2024 | [Link](https://arxiv.org/abs/2406.09289) |
| **Surgical, Cheap, and Flexible: Mitigating False Refusal in Language Models via Single Vector Ablation** | Residual Stream | Causal Attribution | Vector Arithmetic | ICLR | 2025 | [Link](https://openreview.net/forum?id=SCBn8MCLwc) |
| **Refusal Direction is Universal Across Safety-Aligned Languages** | Residual Stream | Causal Attribution | Vector Arithmetic | NeurIPS | 2025 | [Link](https://openreview.net/forum?id=eWxKpdAdXH) |
| **Truthful or Fabricated? Using Causal Attribution to Mitigate Reward Hacking in Explanations** | Residual Stream | Causal Attribution | Vector Arithmetic | ICML | 2025 | [Link](https://arxiv.org/abs/2504.05294) |
| **Internal Causal Mechanisms Robustly Predict Language Model Out-of-Distribution Behaviors** | Residual Stream | Causal Attribution | Vector Arithmetic | ICML | 2025 | [Link](https://openreview.net/forum?id=wGFEzfhFae) |
| **The Hidden Dimensions of LLM Alignment: A Multi-Dimensional Analysis of Orthogonal Safety Directions** | Residual Stream | Causal Attribution | Vector Arithmetic | ICML | 2025 | [Link](https://openreview.net/forum?id=pH3XAQME6c) |
| **DoLa: Decoding by Contrasting Layers Improves Factuality in Large Language Models** | Residual Stream | Vocab Projection | Vector Arithmetic | ICLR | 2024 | [Link](https://openreview.net/forum?id=Th6NyL07na) |
| **In-Context Sharpness as Alerts: An Inner Representation Perspective for Hallucination Mitigation** | Residual Stream | Vocab Projection | Vector Arithmetic | ICML | 2024 | [Link](https://openreview.net/forum?id=s3e8poX3kb) |
| **TruthX: Alleviating Hallucinations by Editing Large Language Models in Truthful Space** | Residual Stream | Probing | Vector Arithmetic | ACL | 2024 | [Link](https://aclanthology.org/2024.acl-long.483/) |
| **LLMs Know More Than They Show: On the Intrinsic Representation of LLM Hallucinations** | Residual Stream | Probing | Vector Arithmetic | ICLR | 2025 | [Link](https://openreview.net/forum?id=KRnsX5Em3W) |
| **Multi-Attribute Steering of Language Models via Targeted Intervention** | Residual Stream | Gradient Detection | Vector Arithmetic | ACL | 2025 | [Link](https://arxiv.org/abs/2502.12446) |
| **Improving Instruction-Following in Language Models through Activation Steering** | Residual Stream | - | Vector Arithmetic | ICLR | 2025 | [Link](https://openreview.net/forum?id=wozhdnRCtw) |
| **On the Role of Attention Heads in Large Language Model Safety** | MHA | Causal Attribution | Amplitude Manipulation | ICLR | 2025 | [Link](https://openreview.net/forum?id=h0Ak8A5yqw) |
| **Refine Large Language Model Fine-tuning via Instruction Vector** | MHA | Causal Attribution | Targeted Optimization | ArXiv | 2024 | [Link](https://arxiv.org/abs/2406.12227) |
| **Towards Understanding Safety Alignment: A Mechanistic Perspective from Safety Neurons** | Neuron | Causal Attribution | Amplitude Manipulation | ArXiv | 2025 | [Link](https://openreview.net/forum?id=1NkrxqY4jK) |
| **Whispering Experts: Neural Interventions for Toxicity Mitigation in Language Models** | Neuron | Magnitude Analysis | Amplitude Manipulation | ICML | 2024 | [Link](https://openreview.net/forum?id=2P6GVfSrfZ) |
| **H-Neurons: On the Existence, Impact, and Origin of Hallucination-Associated Neurons in LLMs** | Neuron | Magnitude Analysis | Amplitude Manipulation | ArXiv | 2025 | [Link](https://arxiv.org/abs/2512.01797) |
| **Understanding and Enhancing Safety Mechanisms of LLMs via Safety-Specific Neuron** | Neuron | Magnitude Analysis | Targeted Optimization | ICLR | 2025 | [Link](https://openreview.net/forum?id=yR47RmND1m) |
| **Neuron-Aware Data Selection in Instruction Tuning for Large Language Models** | Neuron | Magnitude Analysis | - | ICLR | 2026 | [Link](https://openreview.net/forum?id=uq6UWRgzMr) |
| **Precision Knowledge Editing: Enhancing Safety in Large Language Models** | Neuron | Magnitude Analysis | Targeted Optimization | ArXiv | 2025 | [Link](https://arxiv.org/abs/2410.03772) |
| **Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet** | SAE Feature | Magnitude Analysis | Amplitude Manipulation | Blog | 2024 | [Link](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html) |
| **Breaking Bad Tokens: Detoxification of LLMs Using Sparse Autoencoders** | SAE Feature | Magnitude Analysis | Amplitude Manipulation | EMNLP | 2025 | [Link](https://aclanthology.org/2025.emnlp-main.641/) |
| **Understanding Refusal in Language Models with Sparse Autoencoders** | SAE Feature | Magnitude Analysis | Amplitude Manipulation | EMNLP | 2025 | [Link](https://aclanthology.org/2025.findings-emnlp.338/) |
| **Safe-SAIL: Towards a Fine-grained Safety Landscape of Large Language Models via Sparse Autoencoder Interpretation Framework** | SAE Feature | Magnitude Analysis | Amplitude Manipulation | ArXiv | 2025 | [Link](https://arxiv.org/abs/2509.18127) |
| **AxBench: Steering LLMs? Even Simple Baselines Outperform Sparse Autoencoders** | SAE Feature | Magnitude Analysis | Vector Arithmetic | ICML | 2025 | [Link](https://openreview.net/forum?id=K2CckZjNy0) |
| **Saif: A sparse autoencoder framework for interpreting and steering instruction following of language models** | SAE Feature | Magnitude Analysis | Vector Arithmetic | ArXiv | 2025 | [Link](https://arxiv.org/abs/2502.11356) |
| **Training Superior Sparse Autoencoders for Instruct Models** | SAE Feature | Magnitude Analysis | Vector Arithmetic | ArXiv | 2025 | [Link](https://arxiv.org/abs/2506.07691) |
| **Mechanistic Data Attribution: Tracing the Training Origins of Interpretable LLM Units** | SAE Feature | Gradient Detection | - | ArXiv | 2026 | [Link](https://arxiv.org/abs/2601.21996) |
| **Towards Secure Tuning: Mitigating Security Risks Arising from Benign Instruction Fine-Tuning** | Token Embedding | Gradient Detection | Vector Arithmetic | ArXiv | 2025 | [Link](https://arxiv.org/abs/2507.18043) |
| **Pierce the Mists, Greet the Sky: Decipher Knowledge Overshadowing via Knowledge Circuit Analysis** | MHA & FFN | Circuit Discovery | Targeted Optimization | EMNLP | 2025 | [Link](https://aclanthology.org/2025.emnlp-main.781/) |
| **On Localizing and Deleting Toxic Memories in Large Language Models** | FFN | Causal Attribution | Targeted Optimization | NAACL | 2025 | [Link](https://aclanthology.org/2025.findings-naacl.129.pdf) |
| **Mechanistic Knobs in LLMs: Retrieving and Steering High-Order Semantic Features via Sparse Autoencoders** | SAE Feature | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2601.02978) |
| **Fine-Grained Activation Steering: Steering Less, Achieving More** | MHA | Magnitude Analysis | Vector Arithmetic | ICLR | 2026 | [Link](https://arxiv.org/abs/2602.04428) |
| **Concept Heterogeneity-aware Representation Steering** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ICML | 2026 | [Link](https://arxiv.org/abs/2603.02237) |
| **Analysing the Safety Pitfalls of Steering Vectors** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2603.24543) |
| **What Drives Representation Steering? A Mechanistic Case Study on Steering Refusal** | Residual Stream | Causal Attribution | Vector Arithmetic | EMNLP | 2026 | [Link](https://arxiv.org/abs/2604.08524) |
| **Beyond Steering Vector: Flow-based Activation Steering for Inference-Time Intervention** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2605.05892) |
| **Non-linear Interventions on Large Language Models** | Residual Stream | Causal Attribution | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2605.14749) |
| **Universal Boosts, Specific Suppressors: Sparse Autoencoder Steering of Medical Vision-Language Models** | SAE Feature | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2605.24977) |
| **Beyond a Single Direction: Chain-of-Thought Disrupts Simple Steering of Refusal** | Residual Stream | Causal Attribution | Vector Arithmetic | ICML | 2026 | [Link](https://arxiv.org/abs/2605.26772) |
| **Where Does Toxicity Live? Mechanistic Localization and Targeted Suppression in Language Models** | Neuron | Causal Attribution | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2605.27997) |
| **Steering LLMs? Actually, Sparse Autoencoders can outperform simple baselines** | SAE Feature | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2605.31183) |
| **Adversarial Robustness of Activation Steering in Large Language Models** | Residual Stream | Magnitude Analysis | Vector Arithmetic | EMNLP | 2026 | [Link](https://arxiv.org/abs/2606.07696) |
| **Shared Latent Structures Enable Unified Backdoor Detection and Mitigation in LLMs** | SAE Feature | Causal Attribution | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.07963) |
| **Pre-Intervention Prediction of Sparse Autoencoder Steering Side Effects** | SAE Feature | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.08365) |
| **Activation Steering Induces Emergent Misalignment: Steering Vector Construction and Comprehensive Evaluation** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.08682) |
| **High-Dimensional Random Projection for Activation Steering in Language Models** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.15092) |
| **GEMS: Geometric Constraints Enable Multi-Semantic Superposition in LLMs** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.19946) |
| **Actionable Activation Directions for Detecting and Mitigating Emergent Misalignment Across Language Model Families** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.20225) |
| **Agent MechSuits: Mechanistic Subspace Safety Steering for Multi-Turn CLI Agents** | Residual Stream | Probing | Vector Arithmetic | NeurIPS | 2026 | [Link](https://arxiv.org/abs/2606.22673) |
| **Perfect Detection, Failed Control: The Geometry of Knowing vs. Steering in Language Models** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.24952) |
| **Detecting and Controlling Sycophancy with Cascading Linear Features** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.26155) |
| **Discovering Millions of Interpretable Features with Sparse Autoencoders** | SAE Feature | Magnitude Analysis | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.26620) |
| **Internal-State Probes Read the Situation, Not the Action: Three Negative Results for Pre-Action Misalignment Monitoring** | Residual Stream | Probing | - | ICML | 2026 | [Link](https://arxiv.org/abs/2606.30449) |
| **Mechanistic Interpretability of LLM Jailbreaks via Internal Attribution Graphs** | Residual Stream | Circuit Discovery | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2607.07903) |
| **When Are Sparse Feature Interventions Actually Localized? Matched Evaluation for SAE-Based Safety Control** | SAE Feature | Causal Attribution | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2607.10226) |
| **Conditional Optimal Bridge for Riemannian Activation Steering** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2607.10517) |
| **HyperSafe: Inference-Time Safety Recovery for Fine-Tuned Language Models** | Residual Stream | Magnitude Analysis | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2607.11475) |
| **Breaking Refusal in the First Half: A Mechanistic Study of the Prefill Jailbreak** | Residual Stream | Causal Attribution | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2607.14147) |
| **OPIUM: Mitigating Steering Externalities and Over-Refusal via Dual Objective Latent Optimization** | Residual Stream | Causal Attribution | Vector Arithmetic | ICML | 2026 | [Link](https://arxiv.org/abs/2607.19806) |
| **Defense Against LLM Backdoors using Critical Neuron Isolation Pruning** | Neuron | Magnitude Analysis | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2607.19894) |
| **Where Steering Signals Come From: Activation Source Selection in Activation Steering** | Residual Stream | Causal Attribution | Vector Arithmetic | EMNLP | 2026 | [Link](https://arxiv.org/abs/2607.25270) |
| **Architectural Backdoors in Vision-Language Model Supply Chains via Representation Steering** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2607.25479) |
| **Minimizing Targeted Activations: What Changes When a Prompt Suppresses an Evaluation Readout?** | Residual Stream | Gradient Detection | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2607.25907) |
| **Inverted Detection and Control in Steering Vectors** | Residual Stream | Probing | Vector Arithmetic | NeurIPS | 2026 | [Link](https://arxiv.org/abs/2608.02957) |
| **MMAligner: Safeguarding Multimodal Large Language Models through Representation Calibration** | Residual Stream | Magnitude Analysis | Vector Arithmetic | CCS | 2026 | [Link](https://arxiv.org/abs/2608.05909) |
| **Deployable Per-Instance Multi-Layer Activation Steering for Large Language Models** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ACL | 2026 | [Link](https://arxiv.org/abs/2608.08829) |
| **Multimodal Model Diffing for Feature Discovery and Control** | SAE Feature | Magnitude Analysis | Amplitude Manipulation | NeurIPS | 2026 | [Link](https://arxiv.org/abs/2608.09928) |
| **Actionable Hallucination Detection: Translating Latent Uncertainty into Agentic Critique** | Residual Stream | Causal Attribution | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2608.10430) |
| **Data Attribution of Emergent Misalignment with Persona Features** | SAE Feature | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2608.11025) |
| **Tripwire: Triggering Aligned Refusal via Statistically Certified Safety Neurons** | Neuron | Magnitude Analysis | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2608.14392) |
| **Mitigating Reasoning-Induced Misalignment via Safety-Direction Penalty** | Residual Stream | Probing | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2608.23497) |
| **SteerCheck: Attribution Specificity and Alignment Leakage in Activation-Steering Audits** | Residual Stream | Causal Attribution | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2608.24335) |
| **Circuit Discovery Helps Detect LLM Jailbreaking: A Mechanistic Interpretability Study** | MHA & FFN | Circuit Discovery | Amplitude Manipulation | ICML | 2026 | [Link](https://arxiv.org/abs/2608.27504) |
| **REINS: Refusal-Enhanced Inhibitory Steering with Sparse Autoencoder Features** | SAE Feature | Magnitude Analysis | Vector Arithmetic | EMNLP | 2026 | [Link](https://arxiv.org/abs/2608.28233) |
| **How Language Models Choose Sides: Internal Representations of Instruction Hierarchy** | Residual Stream | Probing | Vector Arithmetic | ICML | 2026 | [Link](https://arxiv.org/abs/2608.28648) |
| **Beyond Token-Level Guidance: Inference-Time Alignment of Specialized LLMs via Cross-Family Representation Steering** | Residual Stream | Magnitude Analysis | Vector Arithmetic | EMNLP | 2026 | [Link](https://arxiv.org/abs/2608.30319) |
| **Do VLMs Share Safety Neurons Across Modalities?** | Neuron | Causal Attribution | Amplitude Manipulation | EMNLP | 2026 | [Link](https://arxiv.org/abs/2608.30750) |
| **GAPS: Dimension-Level Gates for Conditional Activation Steering** | Residual Stream | Magnitude Analysis | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2609.01878) |
| **Locating and Steering Refusal Beyond Attention** | Residual Stream | Causal Attribution | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2609.04721) |
| **GEOSTEER: Geodesic Optimization for Activation Steering in Large Language Models** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2609.10658) |
| **Hallucination Neurons and Where to Find Them: An Investigation into the existence of Hallucination Neurons** | Neuron | Probing | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2609.29781) |
| **Minimally Invasive Steering of Language Models** | Residual Stream | Gradient Detection | Vector Arithmetic | NeurIPS | 2026 | [Link](https://arxiv.org/abs/2609.30218) |
| **LocUS: Head Selection and Subspace Projection for Targeted Activation Steering** | MHA | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2609.31122) |
| **How to Tame a Multi-Headed Hydra? Adaptive Multi-Category Safety Steering for Large Language Models** | MHA | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2609.34514) |
| **Less Sycophancy, Stronger Refusal? Lessons for AI Safety from Mechanistic Interpretability** | Residual Stream | Causal Attribution | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2609.35544) |
| **Faithful Dual-constrained Erasure for Robust LLM Safety Alignment** | Residual Stream | Magnitude Analysis | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2609.39279) |
| **Frequency Is Not Sensitivity Identifying Safety-Sensitive Experts in Sparse MoE LLM** | FFN | Magnitude Analysis | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2610.02910) |
| **Readable Before Actionable: Causal Tracing of Indirect Prompt Injection** | Residual Stream | Causal Attribution | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2610.05295) |
| **Probing and Steering for Safety-Relevant Behaviours in Large Language Models** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2610.30363) |
| **When Visual Evidence Is Insufficient: How Instructions, Post-Training, and Internal Activations Shape Refusal in Multimodal Language Models** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2610.37430) |
| **Information-Theoretic Design of Sparse Autoencoder-Based Steering** | SAE Feature | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.01378) |
| **When Should an LLM Steering Edit Depend on the Input?** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.04757) |
| **Forcing a Letter Suppresses Refusal: Mechanistic Evidence from WMDP** | Residual Stream | Causal Attribution | Vector Arithmetic | EMNLP | 2026 | [Link](https://arxiv.org/abs/2611.08639) |
| **Data-Efficient LLM Safety Alignment Guided by Interpretable Features** | SAE Feature | Causal Attribution | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.16183) |
| **Creating Steering Vectors via Input Optimisation** | Residual Stream | Gradient Detection | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.17481) |
| **Can Mechanistic Interpretability Help Explain LLM Agent Failures? A Case Study on Web Element Hallucination** | MHA & FFN | Circuit Discovery | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.18514) |
| **Refusal Register is Causally Steerable: Decomposing the Refusal Direction into Category-Aligned Components in Gemma-2-9B-IT** | Residual Stream | Causal Attribution | Vector Arithmetic | ICML | 2026 | [Link](https://arxiv.org/abs/2611.20405) |
| **Nothing to Declare: Steering a single neuron increases concealment in AI teams** | Neuron | Magnitude Analysis | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.24475) |
| **Autonomous Parameter Surgery: How LLMs Implant Selective Backdoors into Language Models** | Neuron | Gradient Detection | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.27920) |
| **Sparse-to-Sparse Feature Learning for Cross-Layer Analysis and Steering** | SAE Feature | Causal Attribution | Vector Arithmetic | ACL | 2026 | [Link](https://arxiv.org/abs/2611.33640) |
| **Creativity and Hallucinations Share Mechanisms in LLMs** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.35273) |
| **Tell Models Where to Deviate: Fine-Grained Dynamic Residual Steering for Mitigating Hallucinations in Large Vision-Language Models** | MHA | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.38994) |
| **Extending Difference-in-Means Activation Steering with Reference Points and Covariance Structure** | Residual Stream | Causal Attribution | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2612.00787) |
| **UnCommit: Unlearning Overcommitment to Reduce Hallucinations in Large Language Models** | FFN | Magnitude Analysis | Targeted Optimization | AAAI | 2026 | [Link](https://arxiv.org/abs/2612.03002) |
| **Suspicion of the user outlasts a refused jailbreak through a neural circuit in language models** | MHA & FFN | Circuit Discovery | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2612.07331) |
| **Revisiting Activation Steering Through an Optimization Lens** | Residual Stream | Magnitude Analysis | Vector Arithmetic | NeurIPS | 2026 | [Link](https://arxiv.org/abs/2612.08673) |
| **Reading and Writing: Testing Natural Language as a Causal Channel for Refusal** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2612.08720) |
| **Where, When, and How to Steer Diffusion Language Models** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2612.11158) |
| **Dynamic Multimodal Activation Steering for Hallucination Mitigation in Large Vision-Language Models** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ICLR | 2026 | [Link](https://arxiv.org/abs/2602.21704) |
| **Compiling Activation Steering into Weights via Null-Space Constraints for Stealthy Backdoors** | Residual Stream | Probing | Targeted Optimization | ACL | 2026 | [Link](https://arxiv.org/abs/2604.12359) |
| **Transcoders Trace Visual Grounding and Hallucinations in Vision-Language Models** | SAE Feature | Circuit Discovery | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2605.22902) |
| **Steer Where It Matters: Token-Level Visual-Sensitivity Steering for LVLMs Hallucination Mitigation** | MHA | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.07647) |
| **AURORA: Asymmetry and Update-Induced Rotation for Robust Hallucination Detection in Large Language Models** | Residual Stream | Gradient Detection | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.29545) |
| **Faithfulness to Refusal: A Causal Audit of Neuron Selectors** | Neuron | Gradient Detection | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2607.05355) |
| **When Words Are Safe But Actions Kill: Probing Physical Jailbreak Beyond Textual Jailbreak in Hidden-State Risk Space** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2607.15218) |
| **Policy Gradient Steering: Interventions from Behavioral Objectives** | Residual Stream | Gradient Detection | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2607.27574) |
| **Cross-Family Universality of Behavioral Axes via Anchor-Projected Representations** | Residual Stream | Probing | Vector Arithmetic | NeurIPS | 2026 | [Link](https://arxiv.org/abs/2605.09875) |
| **CoT is Not the Chain of Truth: An Empirical Internal Analysis of Reasoning LLMs for Fake News Generation** | MHA | Causal Attribution | Targeted Optimization | ICML | 2026 | [Link](https://arxiv.org/abs/2602.04856) |
| **Beyond Linear Activation Steering: Invertible Latent Transformations for Controlling LLM Behavior** | Residual Stream | Probing | Vector Arithmetic | NeurIPS | 2026 | [Link](https://arxiv.org/abs/2606.08454) |


#### Fairness and Bias
| Paper | Object | Localizing Method | Steering Method | Venue | Year | Link |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| **Entangled in Representations: Mechanistic Investigation of Cultural Biases in Large Language Models** | Residual Stream | Causal Attribution | - | ArXiv | 2025 | [Link](https://arxiv.org/abs/2508.08879) |
| **MPF: Aligning and Debiasing Language Models Post Deployment via Multi Perspective Fusion** | Residual Stream | - | Amplitude Manipulation | ICML | 2025 | [Link](https://arxiv.org/abs/2507.02595) |
| **Mitigate Position Bias in LLMs via Scaling a Single Hidden States Channel** | Residual Stream | Magnitude Analysis | Amplitude Manipulation | ACL | 2025 | [Link](https://aclanthology.org/2025.findings-acl.316/) |
| **Analysing Moral Bias in Finetuned LLMs through Mechanistic Interpretability** | Residual Stream | Causal Attribution | Amplitude Manipulation | ArXiv | 2025 | [Link](https://arxiv.org/abs/2510.12229) |
| **Investigating Gender Bias in Language Models Using Causal Mediation Analysis** | MHA | Causal Attribution | Amplitude Manipulation | NeurIPS | 2020 | [Link](https://proceedings.neurips.cc/paper/2020/file/92650b2e92217715fe312e6fa7b90d82-Paper.pdf) |
| **Dissecting Bias in LLMs: A Mechanistic Interpretability Perspective** | MHA | Magnitude Analysis | Amplitude Manipulation | TMLR | 2025 | [Link](https://openreview.net/forum?id=EpQ2CBJTjD) |
| **Linear Representations of Political Perspective Emerge in Large Language Models** | MHA | Probing | Vector Arithmetic | ICLR | 2025 | [Link](https://openreview.net/forum?id=rwqShzb9li) |
| **Tracing Positional Bias in Financial Decision-Making: Mechanistic Insights from Qwen2.5** | MHA | Magnitude Analysis | - | ICAIF | 2025 | [Link](https://arxiv.org/abs/2508.18427) |
| **Eliminating Position Bias of Language Models: A Mechanistic Approach** | MHA | Magnitude Analysis | Amplitude Manipulation | ICLR | 2025 | [Link](https://openreview.net/forum?id=fvkElsJOsN) |
| **Identifying and Adapting Transformer-Components Responsible for Gender Bias in an English Language Model** | MHA | Causal Attribution | Targeted Optimization | ACLWS | 2023 | [Link](https://aclanthology.org/2023.blackboxnlp-1.29/) |
| **Locating and Mitigating Gender Bias in Large Language Models** | FFN | Causal Attribution | Targeted Optimization | ICIC | 2024 | [Link](https://arxiv.org/abs/2403.14409) |
| **Elucidating Mechanisms of Demographic Bias in LLMs for Healthcare** | FFN | Causal Attribution | Amplitude Manipulation | EMNLP | 2025 | [Link](https://aclanthology.org/2025.findings-emnlp.789) |
| **Anchored Answers: Unravelling Positional Bias in GPT-2's Multiple-Choice Questions** | FFN | Vocab Projection | Targeted Optimization | ACL | 2025 | [Link](https://aclanthology.org/2025.findings-acl.124/) |
| **Understanding and Mitigating Gender Bias in LLMs via Interpretable Neuron Editing** | Neuron | Circuit Discovery | Targeted Optimization | ArXiv | 2025 | [Link](https://arxiv.org/abs/2501.14457) |
| **The Devil is in the Neurons: Interpreting and Mitigating Social Biases in Pre-trained Language Models** | Neuron | Gradient Detection | Amplitude Manipulation | ICLR | 2024 | [Link](https://openreview.net/forum?id=SQGUDc9tC8) |
| **The Amplifying Mirror: Locating and Steering the Partisan Direction inside a Large Language Model** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.08792) |
| **Inside the Unfair Judge: A Mechanistic Interpretability Account of LLM-as-Judge Bias** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2607.11871) |
| **Beyond Bias Scores: Answerability Confounds in Activation Steering with Gradient-Constrained Direction Design (GCD)** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2610.17641) |
| **Many Biases, One Circuit: Post-Training Tunes a Pretrained Cue-Routing Mechanism** | MHA & FFN | Circuit Discovery | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2610.22937) |
| **Steering What VLMs Should See Beyond the Limits of Prompting** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.39630) |
| **Mitigating the Fairness Steering Tax by Complementing Prompting with Adaptive Activation Steering** | Residual Stream | Probing | Vector Arithmetic | ACL | 2026 | [Link](https://arxiv.org/abs/2612.06759) |
| **Who Wins the Conflict? Mechanistic Interpretability of Text Bias in Audio LLMs** | Residual Stream | Causal Attribution | Amplitude Manipulation | EMNLP | 2026 | [Link](https://arxiv.org/abs/2606.18924) |
| **LLMs Silently Correct African American English: Auditing and Mitigating Dialect Bias via Activation Steering** | SAE Feature | Causal Attribution | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2607.06845) |
| **MUtE: A Dual Framework for Concept Erasure and Counterfactual Interventions** | Residual Stream | Probing | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2609.11253) |

#### Persona and Role
| Paper | Object | Localizing Method | Steering Method | Venue | Year | Link |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| **The Assistant Axis: Situating and Stabilizing the Default Persona of Language Models** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2601.10387) |
| **Can Role Vectors Affect LLM Behaviour?** | Residual Stream | Causal Attribution | Vector Arithmetic | EMNLP | 2025 | [Link](https://aclanthology.org/2025.findings-emnlp.963/) |
| **Persona vectors: Monitoring and controlling character traits in language models** | Residual Stream | Causal Attribution | Vector Arithmetic | ArXiv | 2025 | [Link](https://arxiv.org/abs/2507.21509) |
| **From Monolingual to Bilingual: Investigating Language Conditioning in Large Language Models for Psycholinguistic Tasks** | Residual Stream | Probing | - | AACL | 2025 | [Link](https://aclanthology.org/2025.findings-ijcnlp.60/) |
| **Mechanistic Interpretability of Emotion Inference in Large Language Models** | Residual Stream | Probing | Vector Arithmetic | ACL | 2025 | [Link](https://aclanthology.org/2025.findings-acl.679/) |
| **Personality as a Probe for LLM Evaluation: Method Trade-offs and Downstream Effects** | Residual Stream | Causal Attribution | Vector Arithmetic | NeurIPS | 2025 | [Link](https://openreview.net/forum?id=TWbcIU0DBr) |
| **Steering Llama 2 via Contrastive Activation Addition** | Residual Stream | Causal Attribution | Vector Arithmetic | ACL | 2024 | [Link](https://aclanthology.org/2024.acl-long.828/) |
| **Probing then Editing Response Personality of Large Language Models** | Residual Stream | Probing | Targeted Optimization | COLM | 2025 | [Link](https://openreview.net/pdf?id=z9SbcYYP0M) |
| **Neural Transparency: Mechanistic Interpretability Interfaces for Anticipating Model Behaviors for Personalized AI** | Residual Stream | Causal Attribution | - | ArXiv | 2025 | [Link](https://arxiv.org/abs/2511.00230) |
| **From Rational Answers to Emotional Resonance: The Role of Controllable Emotion Generation in Language Models** | Residual Stream | - | Vector Arithmetic | ArXiv | 2025 | [Link](https://arxiv.org/abs/2502.04075) |
| **Psychological Steering in LLMs: An Evaluation of Effectiveness and Trustworthiness** | Residual Stream | Causal Attribution | Vector Arithmetic | ArXiv | 2025 | [Link](https://arxiv.org/abs/2510.04484) |
| **Steering Latent Traits, Not Learned Facts: An Empirical Study of Activation Control Limits** | Residual Stream | Causal Attribution | Vector Arithmetic | ArXiv | 2025 | [Link](https://arxiv.org/abs/2511.18284) |
| **Personality Vector: Modulating Personality of Large Language Models by Model Merging** | Residual Stream | Causal Attribution | Vector Arithmetic | EMNLP | 2025 | [Link](https://aclanthology.org/2025.emnlp-main.1253/) |
| **Billy: Steering large language models via merging persona vectors for creative generation** | Residual Stream | Causal Attribution | Vector Arithmetic | ArXiv | 2025 | [Link](https://arxiv.org/abs/2510.10157) |
| **Personas as a way to model truthfulness in language models** | Residual Stream | Probing | - | EMNLP | 2024 | [Link](https://aclanthology.org/2024.emnlp-main.364/) |
| **Who's asking? User personas and the mechanics of latent misalignment** | Residual Stream | Causal Attribution | Vector Arithmetic | NeurIPS | 2024 | [Link](https://proceedings.neurips.cc/paper_files/paper/2024/file/e40d5118ee8f837729fa877add71c38f-Paper-Conference.pdf) |
| **Understanding How Value Neurons Shape the Generation of Specified Values in LLMs** | Neuron | Causal Attribution | Amplitude Manipulation | EMNLP | 2025 | [Link](https://aclanthology.org/2025.findings-emnlp.501/) |
| **Neuron based Personality Trait Induction in Large Language Models** | Neuron | Causal Attribution | Amplitude Manipulation | ICLR | 2025 | [Link](https://openreview.net/forum?id=LYHEY783Np) |
| **From Yes-Men to Truth-Tellers: Addressing Sycophancy in Large Language Models with Pinpoint Tuning** | Neuron | Causal Attribution | Targeted Optimization | ICML | 2024 | [Link](https://openreview.net/forum?id=d2vONO90Rw) |
| **Creative Collision: Directorial Persona Steering and Competition in Large Language Models** | Residual Stream | Probing | Vector Arithmetic | ICML | 2026 | [Link](https://arxiv.org/abs/2606.16240) |
| **ORBIT: Training-Free Multi-Attribute Behavioral Steering via Orthogonal Subspace Rotation** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.22357) |
| **Mechanistic Personality Analysis of LLMs: Steering Personality via Latent Feature Interventions** | SAE Feature | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.28770) |
| **Understanding the Impact of Linguistic Realization Choices on LLM Stance with Causal Tracing** | Residual Stream | Causal Attribution | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2607.20115) |
| **Intertemporal Preference Steering in Qwen3 via Contrastive Activation Addition** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2608.03892) |
| **Can Activation Steering Capture Multidimensional Authorship Style?** | Residual Stream | Magnitude Analysis | Vector Arithmetic | EMNLP | 2026 | [Link](https://arxiv.org/abs/2609.04792) |
| **The Geometry of Metaphor: Probing and Steering Metaphor Representations in Large Language Models** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2610.31520) |
| **Orthogonal and Parametrized Multi-Attribute Steering of LLMs** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2610.37517) |
| **What Roles Do System Prompts Really Assign? Validating and Steering Occupational Role Vectors in LLMs** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.15989) |
| **Unlearning Model Identity: Ablating LoRA Weights from Question-Based Identity Tuning** | Residual Stream | Causal Attribution | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.28650) |
| **Single-Coordinate Activation Steering for Controllable Social Stance in Language Models** | Neuron | Magnitude Analysis | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.29578) |
| **Scenario-based Probing and Steering Cultural Values in Large Language Models--Extended Version** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.11399) |
| **"Many Are My Names": The Anatomy of the Assistant and Its Personas via Sparse Autoencoders** | SAE Feature | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2608.07852) |
| **Controllable Affective Generation via Latent Vector Steering** | Residual Stream | Causal Attribution | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2608.25569) |



### 2. Improve Capability
#### Logic and Reasoning
| Paper | Object | Localizing Method | Steering Method | Venue | Year | Link |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| **Reasoning-Finetuning Repurposes Latent Representations in Base Models** | Residual Stream | Causal Attribution | Vector Arithmetic | ICML | 2025 | [Link](https://doi.org/10.48550/arXiv.2507.12638) |
| **Improving Reasoning Performance in Large Language Models via Representation Engineering** | Residual Stream | Causal Attribution | Vector Arithmetic | ICLR | 2025 | [Link](https://arxiv.org/abs/2504.19483) |
| **Bottom-up Policy Optimization: Your Language Model Policy Secretly Contains Internal Policies** | Residual Stream | Vocab Projection | Targeted Optimization | ArXiv | 2025 | [Link](https://arxiv.org/abs/2512.19673v1) |
| **Unlocking General Long Chain-of-Thought Reasoning Capabilities of Large Language Models via Representation Engineering** | Residual Stream | Causal Attribution | Vector Arithmetic | ACL | 2025 | [Link](https://aclanthology.org/2025.acl-long.339/) |
| **Probing for Arithmetic Errors in Language Models** | Residual Stream | Probing | - | EMNLP | 2025 | [Link](https://aclanthology.org/2025.emnlp-main.411/) |
| **Eliciting Chain-of-Thought in Base LLMs via Gradient-Based Representation Optimization** | Residual Stream | Probing | Vector Arithmetic | AAAI | 2026 | [Link](https://arxiv.org/abs/2511.19131) |
| **Understanding Reasoning in Thinking Language Models via Steering Vectors** | Residual Stream | Causal Attribution | Vector Arithmetic | ICLR | 2025 | [Link](https://arxiv.org/abs/2506.18167) |
| **Hopping Too Late: Exploring the Limitations of Large Language Models on Multi-Hop Queries** | Residual Stream | Probing | - | EMNLP | 2024 | [Link](https://doi.org/10.18653/v1/2024.emnlp-main.781) |
| **Physics of Language Models: Part 2.1, Grade-School Math and the Hidden Reasoning Process** | Residual Stream | Probing | - | ICLR | 2025 | [Link](https://openreview.net/forum?id=Tn5B6Udq3E) |
| **The Reasoning-Memorization Interplay in Language Models Is Mediated by a Single Direction** | Residual Stream | Causal Attribution | Vector Arithmetic | ACL | 2025 | [Link](https://aclanthology.org/2025.findings-acl.1111/) |
| **Uncovering Latent Chain of Thought Vectors in Language Models** | Residual Stream | Causal Attribution | Vector Arithmetic | ICLR | 2025 | [Link](https://arxiv.org/abs/2409.14026) |
| **Fractional Reasoning via Latent Steering Vectors Improves Inference Time Compute** | Residual Stream | Causal Attribution | Vector Arithmetic | ArXiv | 2025 | [Link](https://arxiv.org/abs/2506.15882) |
| **Steering LLM Reasoning Through Bias-Only Adaptation** | Residual Stream | Causal Attribution | Vector Arithmetic | EMNLP | 2025 | [Link](https://arxiv.org/abs/2505.18706) |
| **Feature Extraction and Steering for Enhanced Chain-of-Thought Reasoning in Language Models** | Residual Stream | Causal Attribution | Vector Arithmetic | EMNLP | 2025 | [Link](https://aclanthology.org/2025.emnlp-main.552/) |
| **ATLAS: Adaptive Test-Time Latent Steering with External Verifiers for Enhancing LLMs' Reasoning** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2601.03093) |
| **Understanding and Steering the Cognitive Behaviors of Reasoning Models at Test-Time** | MHA | Probing | Amplitude Manipulation | ArXiv | 2025 | [Link](https://arxiv.org/abs/2512.24574) |
| **How do Large Language Models Learn In-Context? Query and Key Matrices of In-Context Heads are Two Towers for Metric Learning** | MHA | Magnitude Analysis | Amplitude Manipulation | EMNLP | 2024 | [Link](https://doi.org/10.18653/v1/2024.emnlp-main.192) |
| **Interpreting Arithmetic Mechanism in Large Language Models through Comparative Neuron Analysis** | MHA | Causal Attribution | Amplitude Manipulation | EMNLP | 2024 | [Link](https://aclanthology.org/2024.emnlp-main.193/) |
| **Back Attention: Understanding and Enhancing Multi-Hop Reasoning in Large Language Models** | MHA | Causal Attribution | - | EMNLP | 2025 | [Link](https://aclanthology.org/2025.emnlp-main.567/) |
| **Chain-of-Thought in Large Language Models: Decoding, Projection, and Activation** | MHA & FFN | Magnitude Analysis | - | ArXiv | 2024 | [Link](https://arxiv.org/abs/2412.03944) |
| **Interpreting and Improving Large Language Models in Arithmetic Calculation** | MHA & FFN | Causal Attribution | Targeted Optimization | ICML | 2024 | [Link](https://openreview.net/forum?id=CfOtiepP8s) |
| **A Mechanistic Interpretation of Arithmetic Reasoning in Language Models using Causal Mediation Analysis** | MHA & FFN | Causal Attribution | - | EMNLP | 2023 | [Link](https://doi.org/10.18653/v1/2023.emnlp-main.435) |
| **Uncovering the Interpretation of Large Language Models** | MHA & FFN | Causal Attribution | - | COMPSAC | 2024 | [Link](https://doi.org/10.1109/COMPSAC61105.2024.00143) |
| **Understanding Addition in Transformers** | MHA & FFN | Causal Attribution | Amplitude Manipulation | ICLR | 2024 | [Link](https://openreview.net/forum?id=rIx1YXVWZb) |
| **Inner Thinking Transformer: Leveraging Dynamic Depth Scaling to Foster Adaptive Internal Thinking** | MHA & FFN | Gradient Detection | Targeted Optimization | ACL | 2025 | [Link](https://aclanthology.org/2025.acl-long.1369/) |
| **How does GPT-2 compute greater-than?: Interpreting mathematical abilities in a pre-trained language model** | MHA & FFN | Circuit Discovery | - | NeurIPS | 2023 | [Link](http://papers.nips.cc/paper\_files/paper/2023/hash/efbba7719cc5172d175240f24be11280-Abstract-Conference.html) |
| **Arithmetic Without Algorithms: Language Models Solve Math with a Bag of Heuristics** | MHA & FFN | Circuit Discovery | - | ICLR | 2025 | [Link](https://openreview.net/forum?id=O9YTt26r2P) |
| **Sparse Autoencoders Learn Monosemantic Features in Vision-Language Models** | SAE Feature | Magnitude Analysis | Amplitude Manipulation | ArXiv | 2025 | [Link](https://doi.org/10.48550/arXiv.2504.02821) |
| **Fantastic Reasoning Behaviors and Where to Find Them: Unsupervised Discovery of the Reasoning Process** | SAE Feature | Magnitude Analysis | Amplitude Manipulation | ArXiv | 2025 | [Link](https://arxiv.org/abs/2512.23988) |
| **Reasoning Models Generate Societies of Thought** | SAE Feature | Magnitude Analysis | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2601.10825) |
| **I Have Covered All the Bases Here: Interpreting Reasoning Features in Large Language Models via Sparse Autoencoders** | SAE Feature | Magnitude Analysis | Amplitude Manipulation | ArXiv | 2025 | [Link](https://arxiv.org/abs/2503.18878) |
| **Internal states before wait modulate reasoning patterns** | SAE Feature | Magnitude Analysis | Vector Arithmetic | EMNLP | 2025 | [Link](https://aclanthology.org/2025.findings-emnlp.1012/) |
| **Can we interpret latent reasoning using current mechanistic interpretability tools?** | Token Embedding | Causal Attribution | Amplitude Manipulation | Blog | 2025 | [Link](https://www.alignmentforum.org/posts/YGAimivLxycZcqRFR/can-we-interpret-latent-reasoning-using-current-mechanistic) |
| **Analyzing chain-of-thought prompting in large language models via gradient-based feature attributions** | Token Embedding | Gradient Detection | - | ICML | 2023 | [Link](https://arxiv.org/abs/2307.13339) |
| **Probabilistic Soundness Guarantees in LLM Reasoning Chains** | Token Embedding | Magnitude Analysis | - | EMNLP | 2025 | [Link](https://aclanthology.org/2025.emnlp-main.382/) |
| **Two Experts Are All You Need for Steering Thinking: Reinforcing Cognitive Effort in MoE Reasoning Models Without Additional Training** | FFN | Magnitude Analysis | Amplitude Manipulation | ArXiv | 2025 | [Link](https://doi.org/10.48550/arXiv.2505.14681) |
| **Latent Reward Steering: An Adaptive Inference-Time Framework that Implicitly Promotes Cognitive Behaviors in Reasoning LLMs** | Residual Stream | Probing | Vector Arithmetic | EMNLP | 2026 | [Link](https://arxiv.org/abs/2606.00726) |
| **Unlocking the Black Box of Latent Reasoning: An Interpretability-Guided Approach to Intervention** | Residual Stream | Probing | Vector Arithmetic | ACL | 2026 | [Link](https://arxiv.org/abs/2606.01243) |
| **TIPS: Topological Ill-Posedness Probing and Steering in Large Language Models** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.23590) |
| **Localizing RL-Induced Tool Use to a Single Crosscoder Feature** | SAE Feature | Causal Attribution | Amplitude Manipulation | ICML | 2026 | [Link](https://arxiv.org/abs/2606.26474) |
| **Forecasting With LLMs: Improved Generalization Through Feature Steering** | SAE Feature | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.27199) |
| **Neural Procedural Memory: Empowering LLM Agents with Implicit Activation Steering** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.29824) |
| **Controlling Tool Use with Heading-Specific Activation Steering** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2607.05790) |
| **Are Arithmetic Heuristic Neurons Form-Invariant? A Mechanistic Analysis of Symbols, Text, and Code in LLMs** | Neuron | Causal Attribution | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2607.16693) |
| **Thinking vs. NoThinking: Towards Interpreting Reasoning Mechanisms of Large Language Models via Sparse Autoencoders** | SAE Feature | Causal Attribution | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2608.08168) |
| **You Only Pass Once: Answering and Abstaining Together in a Single Forward Pass of a Frozen Language Model** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2608.14465) |
| **Tunable Tool-Call Rates in LLM Agents via Representation Steering** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2608.25198) |
| **Legible Failures: Detecting and Repairing In-Context Binding Errors** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2609.11216) |
| **Are Stated Reasoning Steps Causally Load-Bearing?** | Residual Stream | Causal Attribution | Amplitude Manipulation | NeurIPS | 2026 | [Link](https://arxiv.org/abs/2609.27038) |
| **Interventional Training Reduces Causal Bypass in In-Context Introspection** | Neuron | Causal Attribution | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2610.38911) |
| **Reasoning or Pattern Exploitation? Mechanistic Insights from RL-Trained Language Models** | SAE Feature | Causal Attribution | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2610.39182) |
| **VERS: Steering Reasoning Models by Editing Their Activation Explanations** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.03040) |
| **Localization Does Not Imply Steerability: A Mechanistic Study of Sign Errors in LLM Mathematics** | Residual Stream | Causal Attribution | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.07478) |
| **AmbiSteer: Selectively Eliciting Ambiguity-Aware Responses in Vision-Language Models** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.17900) |
| **Abstention Direction in Large Language Models: Mechanistic Interpretability of Abstention Across Query Ambiguity, Knowledge Limits, and Safety Alignment** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.20441) |
| **Get Hint-Augmented GRPO Done Right Through Activation Steering** | Residual Stream | Gradient Detection | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.23124) |
| **Does Fallacy Detection Prevent Judgment Change in LLMs under Fallacious Persuasion? Internal Representations and Vector Intervention** | Residual Stream | Causal Attribution | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2612.01248) |
| **A Brief Write Induces Sustained Reasoning: Jacobian Steering of Reasoning Modes** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2612.02867) |
| **SAE++: Cascaded Sparse Autoencoders Learn Multi-Level Visual Concepts in Multimodal LLMs** | SAE Feature | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.16193) |
| **Test, then Route: How Language Models Execute In-Context Conditional Rules Across Models and Languages** | MHA & FFN | Circuit Discovery | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2608.04183) |
| **If It's Not Buggy, Don't Fix It: On the Dynamics of Iterative Bug-fixing with LLMs** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2609.10123) |
| **Cross-modal Steering Vectors Exist Across Both Image and Text Generation** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2610.36269) |
| **From Observation to Explanation: Mechanistic Interpretability of LLM-Generated Code for Principled Repair** | MHA & FFN | Circuit Discovery | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.28153) |

#### Multilingualism
| Paper | Object | Localizing Method | Steering Method | Venue | Year | Link |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| **Importance-based Neuron Allocation for Multilingual Neural Machine Translation** | Neuron | Magnitude Analysis | Amplitude Manipulation | ACL | 2021 | [Link](https://aclanthology.org/2021.acl-long.445/) |
| **On the Multilingual Ability of Decoder-based Pre-trained Language Models: Finding and Controlling Language-Specific Neurons** | Neuron | Magnitude Analysis | Amplitude Manipulation | NAACL | 2024 | [Link](https://aclanthology.org/2024.naacl-long.384/) |
| **Language-Specific Neurons: The Key to Multilingual Capabilities in Large Language Models** | Neuron | Magnitude Analysis | Amplitude Manipulation | ACL | 2024 | [Link](https://aclanthology.org/2024.acl-long.309/) |
| **How do Large Language Models Handle Multilingualism?** | Neuron | Magnitude Analysis | Amplitude Manipulation | NeurIPS | 2024 | [Link](https://proceedings.neurips.cc/paper_files/paper/2024/file/1bd359b32ab8b2a6bbafa1ed2856cf40-Paper-Conference.pdf) |
| **Language Arithmetics: Towards Systematic Language Neuron Identification and Manipulation** | Neuron | Magnitude Analysis | Amplitude Manipulation | ArXiv | 2025 | [Link](https://arxiv.org/abs/2507.22608) |
| **On Relation-Specific Neurons in Large Language Models** | Neuron | Magnitude Analysis | Amplitude Manipulation | EMNLP | 2025 | [Link](https://aclanthology.org/2025.emnlp-main.52/) |
| **LinguaLens: Towards Interpreting Linguistic Mechanisms of Large Language Models via Sparse Auto-Encoder** | Neuron | Magnitude Analysis | Amplitude Manipulation | EMNLP | 2025 | [Link](https://aclanthology.org/2025.emnlp-main.1433/) |
| **Sparse Autoencoders Can Capture Language-Specific Concepts Across Diverse Languages** | SAE Feature | Magnitude Analysis | Amplitude Manipulation | ArXiv | 2025 | [Link](https://arxiv.org/abs/2507.11230) |
| **Large Language Models Share Representations of Latent Grammatical Concepts Across Typologically Diverse Languages** | SAE Feature | Magnitude Analysis | Amplitude Manipulation | NAACL | 2025 | [Link](https://aclanthology.org/2025.naacl-long.312/) |
| **On the Language Neutrality of Pre-trained Multilingual Representations** | Residual Stream | Probing | - | EMNLP | 2020 | [Link](https://aclanthology.org/2020.findings-emnlp.150/) |
| **Can Cross-Lingual Transferability of Multilingual Transformers Be Activated Without End-Task Data?** | Residual Stream | - | Vector Arithmetic | ACL | 2023 | [Link](https://aclanthology.org/2023.findings-acl.796/) |
| **Identifying the Correlation Between Language Distance and Cross-Lingual Transfer in a Multilingual Representation Space** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ACL | 2023 | [Link](https://aclanthology.org/2023.sigtyp-1.3/) |
| **Do Llamas Work in English? On the Latent Language of Multilingual Transformers** | Residual Stream | Vocab Projection | Vector Arithmetic | ACL | 2024 | [Link](https://aclanthology.org/2024.acl-long.820/) |
| **Exploring Alignment in Shared Cross-lingual Spaces** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ACL | 2024 | [Link](https://aclanthology.org/2024.acl-long.344/) |
| **Why do LLaVA Vision-Language Models Reply to Images in English?** | Residual Stream | Probing | Vector Arithmetic | EMNLP | 2024 | [Link](https://aclanthology.org/2024.findings-emnlp.783/) |
| **ShifCon: Enhancing Non-Dominant Language Capabilities with a Shift-based Multilingual Contrastive Framework** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ACL | 2025 | [Link](https://aclanthology.org/2025.acl-long.239/) |
| **Lost in Multilinguality: Dissecting Cross-lingual Factual Inconsistency in Transformer Language Models** | Residual Stream | Vocab Projection | Vector Arithmetic | ACL | 2025 | [Link](https://aclanthology.org/2025.acl-long.253/) |
| **The Semantic Hub Hypothesis: Language Models Share Semantic Representations Across Languages and Modalities** | Residual Stream | Vocab Projection | - | ICLR | 2025 | [Link](https://openreview.net/forum?id=FrFQpAgnGE) |
| **Language Mixing in Reasoning Language Models: Patterns, Impact, and Internal Causes** | Residual Stream | Vocab Projection | Vector Arithmetic | EMNLP | 2025 | [Link](https://aclanthology.org/2025.emnlp-main.132/) |
| **Mechanistic Understanding and Mitigation of Language Confusion in English-Centric Large Language Models** | Residual Stream | Vocab Projection | Vector Arithmetic | EMNLP | 2025 | [Link](https://aclanthology.org/2025.findings-emnlp.37/) |
| **Tracing Multilingual Factual Knowledge Acquisition in Pretraining** | Residual Stream | Vocab Projection | Vector Arithmetic | EMNLP | 2025 | [Link](https://aclanthology.org/2025.findings-emnlp.113/) |
| **Inference-Time Steering for Cross-Lingual Factual Consistency in LLMs** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2607.19243) |
| **Strengthening Target-Language Features: SAE-Based Steering for Multilingual Inference** | SAE Feature | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2608.04904) |
| **BabelSteering: Multilingual Safety Alignment via English Steering Vectors** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2608.16577) |
| **Latent Space Refusal Anchoring for Low-Resource African Languages: Mechanistic Safety Recovery Without Retraining** | SAE Feature | Magnitude Analysis | Vector Arithmetic | ICML | 2026 | [Link](https://arxiv.org/abs/2608.18089) |
| **Shared Circuits for Shared Grammar: Tracing Subject-Verb Agreement Across Languages** | MHA & FFN | Circuit Discovery | Amplitude Manipulation | COLM | 2026 | [Link](https://arxiv.org/abs/2608.18545) |
| **Recurrence Is Not Enough: Causally Validating Multilingual SAE Translation Features in Gemma 2 and 3** | SAE Feature | Causal Attribution | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2609.04808) |
| **Compositional Activation Steering Across Languages and Behaviors with Contextual Gates** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2610.24906) |
| **ORBIT: Offset-based Activation Steering for Cross-lingual Multimodal Fact Verification** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.27421) |
| **Beyond Refusal: Auditing Internal Representations After Safety Fine-Tuning in Romanized Hindi** | Residual Stream | Probing | Vector Arithmetic | ACL | 2026 | [Link](https://arxiv.org/abs/2612.05012) |
| **Want Better Synthetic Data? Steer It: Activation Steering for Low-Resource Language Generation** | Residual Stream | Magnitude Analysis | Vector Arithmetic | EMNLP | 2026 | [Link](https://arxiv.org/abs/2606.18389) |

#### Knowledge Management
| Paper | Object | Localizing Method | Steering Method | Venue | Year | Link |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| **Fine-tuning Done Right in Model Editing** | FFN | Gradient Detection | Targeted Optimization | ICLR | 2026 | [Link](https://arxiv.org/abs/2509.22072) |
| **ACE: Attribution-Controlled Knowledge Editing for Multi-hop Factual Recall** | FFN | Causal Attribution | Targeted Optimization | ICLR | 2026 | [Link](https://arxiv.org/abs/2510.07896) |
| **LoKI: Low-damage Knowledge Implanting of Large Language Models** | FFN | Causal Attribution | Targeted Optimization | AAAI | 2026 | [Link](https://arxiv.org/abs/2505.22120) |
| **Locating and Editing Factual Associations in GPT** | FFN | Causal Attribution | Targeted Optimization | NeurIPS | 2022 | [Link](https://openreview.net/forum?id=-h6WAS6eE4) |
| **Mass-Editing Memory in a Transformer** | FFN | Causal Attribution | Targeted Optimization | ICLR | 2023 | [Link](https://openreview.net/forum?id=MkbcAHIYgyS) |
| **Joint Localization and Activation Editing for Low-Resource Fine-Tuning** | MHA | Magnitude Analysis | Targeted Optimization | ICML | 2025 | [Link](https://openreview.net/forum?id=Lllg9YjAFX) |
| **Taming Knowledge Conflicts in Language Models** | MHA | Magnitude Analysis | Amplitude Manipulation | ICML | 2025 | [Link](https://openreview.net/forum?id=0cEZyhHEks) |
| **Massive Values in Self-Attention Modules are the Key to Contextual Knowledge Understanding** | MHA | Magnitude Analysis | Amplitude Manipulation | ICML | 2025 | [Link](https://openreview.net/forum?id=1SMcxxQiSL) |
| **Cutting Off the Head Ends the Conflict: A Mechanism for Interpreting and Mitigating Knowledge Conflicts in Language Models** | MHA | Causal Attribution | Amplitude Manipulation | ACL | 2024 | [Link](https://doi.org/10.18653/v1/2024.findings-acl.70) |
| **Interpreting Key Mechanisms of Factual Recall in Transformer-Based Language Models** | MHA | Causal Attribution | Amplitude Manipulation | ArXiv | 2024 | [Link](https://arxiv.org/abs/2403.19521) |
| **Llama See, Llama Do: A Mechanistic Perspective on Contextual Entrainment and Distraction in LLMs** | MHA | Causal Attribution | Amplitude Manipulation | ACL | 2025 | [Link](https://aclanthology.org/2025.acl-long.791/) |
| **Attributing Response to Context: A Jensen-Shannon Divergence Driven Mechanistic Study of Context Attribution in Retrieval-Augmented Generation** | MHA | Magnitude Analysis | Amplitude Manipulation | ICLR | 2026 | [Link](https://arxiv.org/abs/2505.16415) |
| **Probing and Boosting Large Language Models Capabilities via Attention Heads** | MHA | Probing | Targeted Optimization | EMNLP | 2025 | [Link](https://aclanthology.org/2025.emnlp-main.1450/) |
| **TIES-Merging: Resolving Interference When Merging Models** | MHA & FFN | Magnitude Analysis | Vector Arithmetic | NeurIPS | 2023 | [Link](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html) |
| **Neuron-Level Knowledge Attribution in Large Language Models** | MHA & FFN | Magnitude Analysis | Amplitude Manipulation | EMNLP | 2024 | [Link](https://aclanthology.org/2024.emnlp-main.191.pdf) |
| **Balancing Speciality and Versatility: a Coarse to Fine Framework for Supervised Fine-tuning Large Language Model** | MHA & FFN | Magnitude Analysis | Targeted Optimization | ACL | 2024 | [Link](https://doi.org/10.18653/v1/2024.findings-acl.445) |
| **Knowledge Localization: Mission Not Accomplished? Enter Query Localization!** | MHA & FFN | Magnitude Analysis | Amplitude Manipulation | ICLR | 2025 | [Link](https://openreview.net/forum?id=tfyHbvFZ0K) |
| **Enhancing Large Language Model Performance with Gradient-Based Parameter Selection** | MHA & FFN | Magnitude Analysis | Targeted Optimization | AAAI | 2025 | [Link](https://doi.org/10.1609/aaai.v39i23.34621) |
| **The Geometry of Forgetting: Analyzing Machine Unlearning through Local Learning Coefficients** | MHA & FFN | Magnitude Analysis | - | ICML | 2025 | [Link](https://openreview.net/forum?id=qKh7Aip3JC) |
| **Knowledge Circuits in Pretrained Transformers** | MHA & FFN | Circuit Discovery | - | NeurIPS | 2024 | [Link](https://proceedings.neurips.cc/paper_files/paper/2024/file/d6df31b1be98e04be48af8bedb95b499-Paper-Conference.pdf) |
| **Towards Secure Tuning: Mitigating Security Risks Arising from Benign Instruction Fine-Tuning** | MHA & FFN | Probing | Targeted Optimization | ArXiv | 2024 | [Link](https://doi.org/10.48550/arXiv.2410.04524) |
| **Unveiling Linguistic Regions in Large Language Models** | MHA & FFN | Gradient Detection | Targeted Optimization | ACL | 2024 | [Link](https://aclanthology.org/2024.acl-long.338/) |
| **Sens-Merging: Sensitivity-Guided Parameter Balancing for Merging Large Language Models** | MHA & FFN | Gradient Detection | Vector Arithmetic | ACL | 2025 | [Link](https://aclanthology.org/2025.findings-acl.984/) |
| **Activation-Guided Consensus Merging for Large Language Models** | MHA & FFN | Magnitude Analysis | Vector Arithmetic | NeurIPS | 2025 | [Link](https://openreview.net/pdf?id=ayzWTxb9ZD) |
| **Dissecting Recall of Factual Associations in Auto-Regressive Language Models** | MHA & FFN | Causal Attribution | - | EMNLP | 2023 | [Link](https://aclanthology.org/2023.emnlp-main.751.pdf) |
| **Multilingual Knowledge Editing with Language-Agnostic Factual Neurons** | Neuron | Magnitude Analysis | Targeted Optimization | COLING | 2025 | [Link](https://aclanthology.org/2025.coling-main.385/) |
| **Journey to the Center of the Knowledge Neurons: Discoveries of Language-Independent Knowledge Neurons and Degenerate Knowledge Neurons** | Neuron | Gradient Detection | Amplitude Manipulation | AAAI | 2024 | [Link](https://ojs.aaai.org/index.php/AAAI/article/view/29735) |
| **IRCAN: Mitigating Knowledge Conflicts in LLM Generation via Identifying and Reweighting Context-Aware Neurons** | Neuron | Gradient Detection | Amplitude Manipulation | NeurIPS | 2024 | [Link](http://papers.nips.cc/paper\_files/paper/2024/hash/08a9e28c96d016dd63903ab51cd085b0-Abstract-Conference.html) |
| **Identifying Query-Relevant Neurons in Large Language Models for Long-Form Texts** | Neuron | Gradient Detection | Amplitude Manipulation | AAAI | 2025 | [Link](https://doi.org/10.1609/aaai.v39i22.34529) |
| **Reviving Your MNEME: Predicting The Side Effects of LLM Unlearning and Fine-Tuning via Sparse Model Diffing** | Neuron | - | Amplitude Manipulation | EMNLP | 2025 | [Link](https://aclanthology.org/2025.emnlp-main.1641/) |
| **Steering Knowledge Selection Behaviours in LLMs via SAE-Based Representation Engineering** | SAE Feature | Magnitude Analysis | Amplitude Manipulation | NAACL | 2025 | [Link](https://aclanthology.org/2025.naacl-long.264.pdf) |
| **SAEs Can Improve Unlearning: Dynamic Sparse Autoencoder Guardrails for Precision Unlearning in LLMs** | SAE Feature | Magnitude Analysis | Amplitude Manipulation | ICML | 2025 | [Link](https://openreview.net/pdf?id=8gFO7ebDLT) |
| **Breaking Bad Tokens: Detoxification of LLMs Using Sparse Autoencoders** | SAE Feature | Magnitude Analysis | Amplitude Manipulation | EMNLP | 2025 | [Link](https://aclanthology.org/2025.emnlp-main.641/) |
| **Sparse Feature Circuits: Discovering and Editing Interpretable Causal Graphs in Language Models** | SAE Feature | Circuit Discovery | Amplitude Manipulation | ICLR | 2025 | [Link](https://arxiv.org/pdf/2403.19647) |
| **Impact of Co-occurrence on Factual Knowledge of Large Language Models** | Residual Stream | Probing | - | EMNLP | 2023 | [Link](https://aclanthology.org/2023.findings-emnlp.518.pdf) |
| **Backward Lens: Projecting Language Model Gradients into the Vocabulary Space** | Residual Stream | Vocab Projection | Targeted Optimization | EMNLP | 2024 | [Link](https://doi.org/10.18653/v1/2024.emnlp-main.142) |
| **ReFT: Representation Finetuning for Language Models** | Residual Stream | Causal Attribution | Targeted Optimization | NeurIPS | 2024 | [Link](https://proceedings.neurips.cc/paper_files/paper/2024/hash/75008a0fba53bf13b0bb3b7bff986e0e-Abstract-Conference.html) |
| **Analysing the Residual Stream of Language Models Under Knowledge Conflicts** | Residual Stream | Probing | - | ArXiv | 2024 | [Link](https://arxiv.org/abs/2410.16090) |
| **How Large Language Models Encode Context Knowledge? A Layer-Wise Probing Study** | Residual Stream | Probing | - | COLING | 2024 | [Link](https://aclanthology.org/2024.lrec-main.722.pdf) |
| **Exploring Concept Depth: How Large Language Models Acquire Knowledge and Concept at Different Layers?** | Residual Stream | Probing | - | COLING | 2025 | [Link](https://aclanthology.org/2025.coling-main.37.pdf) |
| **Transferring Linear Features Across Language Models With Model Stitching** | Residual Stream | Probing | Vector Arithmetic | NeurIPS | 2025 | [Link](https://openreview.net/forum?id=Qvvy0X63Fv) |
| **TimeROME-DLM: Temporal Causal Tracing and Low-Rank Inference-Time Knowledge Editing for Masked Diffusion Language Models** | FFN | Causal Attribution | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.12841) |
| **Vision-Default, Prior-Override: Causal Mechanisms of Perception-Knowledge Conflict in Vision-Language Models** | MHA | Causal Attribution | Amplitude Manipulation | EMNLP | 2026 | [Link](https://arxiv.org/abs/2606.28273) |
| **Towards Mechanistically Understanding Why Memorized Knowledge Fails to Generalize in Large Language Model Finetuning** | MHA & FFN | Circuit Discovery | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2607.08393) |
| **When Do Internal Probes Beat Reading the Answer? Miscalibrated Readouts and Behavior-Concealed Knowledge in Language Models** | Residual Stream | Probing | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2609.04582) |
| **Test-Time Unlearning via Sparse Autoencoder** | SAE Feature | Magnitude Analysis | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2609.16229) |
| **Neuralyzing the Trace: Selective Representation-Level Unlearning with Contrastive Sparse Autoencoders** | SAE Feature | Magnitude Analysis | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2609.31056) |
| **SIEVE: Selective attention-value Suppression for Vision-Language Models Unlearning** | MHA | Causal Attribution | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2610.01962) |
| **Certified Mechanistic Edits: Behavioral Guarantees for Skill Removal and Preservation** | Residual Stream | Causal Attribution | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2610.03502) |
| **Which Knowledge Should LLMs Trust? Uncovering a Generalizable Steering Direction Across Knowledge Conflicts** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2610.20067) |
| **Protecting Sensitive Knowledge Under LLM Unlearning: The Proxy Threat and a Superposition-Aware Defense** | Residual Stream | Magnitude Analysis | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.15013) |
| **Auditing Post-Training Unlearning in Diffusion Language Models using Sparse Autoencoders** | SAE Feature | Magnitude Analysis | Targeted Optimization | NeurIPS | 2026 | [Link](https://arxiv.org/abs/2611.27652) |
| **Understanding Sparse Autoencoder Dictionary Size for Unlearning and Mechanistic Interpretability in LLMs** | SAE Feature | Magnitude Analysis | Targeted Optimization | ACL | 2026 | [Link](https://arxiv.org/abs/2611.35253) |
| **Where, What, and How to Forget: A Causal-Geometric Framework for Selective Capability Unlearning** | Residual Stream | Causal Attribution | Targeted Optimization | NeurIPS | 2026 | [Link](https://arxiv.org/abs/2611.35555) |
| **CAUSE: Context-Anchored State Editing for Modality-Consistent Multimodal Unlearning** | Residual Stream | Gradient Detection | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.37104) |
| **Mitigating Knowledge Conflicts in Retrieval-Augmented Generation via Inference-Time Representation Editing** | Residual Stream | Magnitude Analysis | Vector Arithmetic | NeurIPS | 2026 | [Link](https://arxiv.org/abs/2612.01132) |
| **How Does Context Reach the Decision? A Mechanistic Analysis of LLM-based Entity Disambiguation** | Residual Stream | Causal Attribution | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2612.18440) |
| **ASRU: Activation Steering Meets Reinforcement Unlearning for Multimodal Large Language Models** | Residual Stream | Magnitude Analysis | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2605.15687) |
| **Measuring the Depth of LLM Unlearning via Activation Patching** | Residual Stream | Causal Attribution | Amplitude Manipulation | EMNLP | 2026 | [Link](https://arxiv.org/abs/2605.24614) |
| **The More Popular, The Harder to Forget: Adaptive Popularity for LLM Unlearning** | Residual Stream | Gradient Detection | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2608.14229) |
| **Suppressed, Not Erased: A Representational Trace of Edited Facts Survives Even Weight-Free Knowledge Editing** | Residual Stream | Vocab Projection | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2609.18985) |
| **Expert-Aware Causal Tracing of Factual Recall in Sparse MoE Language Models** | FFN | Causal Attribution | - | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.03780) |
| **ParamMute: Suppressing Knowledge-Critical FFNs for Faithful Retrieval-Augmented Generation** | FFN | Magnitude Analysis | Amplitude Manipulation | NeurIPS | 2025 | [Link](https://openreview.net/forum?id=CyUq9D99vE) |


### 3. Improve Efficiency

#### Efficient Training
| Paper | Object | Localizing Method | Steering Method | Venue | Year | Link |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| **Task-Specific Skill Localization in Fine-tuned Language Models** | Neuron | Magnitude Analysis | Targeted Optimization | ICML | 2023 | [Link](https://arxiv.org/abs/2302.06600) |
| **LANDeRMT: Dectecting and Routing Language-Aware Neurons for Selectively Finetuning LLMs to Machine Translation** | Neuron | Gradient Detection | Targeted Optimization | ACL | 2024 | [Link](https://aclanthology.org/2024.acl-long.656/) |
| **Sparse is enough in fine-tuning pre-trained large language models** | Neuron | Gradient Detection | Targeted Optimization | ICML | 2024 | [Link](https://dl.acm.org/doi/10.5555/3692070.3693945) |
| **Fine-tuning Happens in Tiny Subspaces: Exploring Intrinsic Task-specific Subspaces of Pre-trained Language Models** | Neuron | Magnitude Analysis | Targeted Optimization | ACL | 2023 | [Link](https://aclanthology.org/2023.acl-long.95/) |
| **Let's Focus on Neuron: Neuron-Level Supervised Fine-tuning for Large Language Model** | Neuron | Magnitude Analysis | Targeted Optimization | COLING | 2025 | [Link](https://aclanthology.org/2025.coling-main.630/) |
| **Language-Specific Neurons Do Not Facilitate Cross-Lingual Transfer** | Neuron | Magnitude Analysis | Targeted Optimization | ACL | 2025 | [Link](https://aclanthology.org/2025.insights-1.6/) |
| **Sparse Subnetwork Enhancement for Underrepresented Languages in Large Language Models** | Neuron | Magnitude Analysis | Targeted Optimization | AACL | 2025 | [Link](https://arxiv.org/abs/2510.13580) |
| **How do Large Language Models Handle Multilingualism?** | Neuron | Causal Attribution | Targeted Optimization | NeurIPS | 2024 | [Link](https://proceedings.neurips.cc/paper_files/paper/2024/file/1bd359b32ab8b2a6bbafa1ed2856cf40-Paper-Conference.pdf) |
| **Optimizing Multimodal Language Models through Attention-based Interpretability** | MHA | Magnitude Analysis | Targeted Optimization | ICAI | 2025 | [Link](https://arxiv.org/abs/2511.23375) |
| **In-context Learning and Induction Heads** | MHA | Magnitude Analysis | - | ArXiv | 2022 | [Link](https://arxiv.org/abs/2209.11895) |
| **How Transformers Implement Induction Heads: Approximation and Optimization Analysis** | MHA | Magnitude Analysis | - | ArXiv | 2024 | [Link](https://openreview.net/forum?id=1lFZusYFHq) |
| **What needs to go right for an induction head? a mechanistic study of in-context learning circuits and their formation** | MHA | Magnitude Analysis | - | ICML | 2024 | [Link](https://dl.acm.org/doi/abs/10.5555/3692070.3693925) |
| **The developmental landscape of in-context learning** | MHA | Magnitude Analysis | - | TLMR | 2025 | [Link](https://arxiv.org/abs/2402.02364) |
| **In-Context Meta Learning Induces Multi-Phase Circuit Emergence** | MHA | Magnitude Analysis | - | ICLR | 2025 | [Link](https://openreview.net/forum?id=LNMfzv8TNb) |
| **Joint Localization and Activation Editing for Low-Resource Fine-Tuning** | MHA | Magnitude Analysis | Vector Arithmetic | ICML | 2025 | [Link](https://openreview.net/pdf?id=Lllg9YjAFX) |
| **The slingshot mechanism: An empirical study of adaptive optimizers and the Grokking Phenomenon** | MHA & FFN | Magnitude Analysis | - | NeurIPS | 2022 | [Link](https://openreview.net/pdf?id=lY1e0PNkSJ) |
| **Explaining grokking through circuit efficiency** | MHA & FFN | Magnitude Analysis | - | ArXiv | 2023 | [Link](https://arxiv.org/pdf/2309.02390) |
| **Towards Empirical Interpretation of Internal Circuits and Properties in Grokked Transformers on Modular Polynomials** | MHA & FFN | Magnitude Analysis | - | TMLR | 2024 | [Link](https://openreview.net/forum?id=MzSf70uXJO) |
| **Progress measures for grokking via mechanistic interpretability** | MHA & FFN | Magnitude Analysis | - | ICLR | 2023 | [Link](https://openreview.net/forum?id=9XFSbDPmdW) |
| **Predicting grokking long before it happens: A look into the loss landscape of models which grok** | MHA & FFN | Magnitude Analysis | - | ArXiv | 2023 | [Link](https://arxiv.org/abs/2306.13253) |
| **Exploring Grokking: Experimental and Mechanistic Investigations** | MHA & FFN | Magnitude Analysis | - | ArXiv | 2024 | [Link](https://arxiv.org/pdf/2412.10898) |
| **Omnigrok: Grokking Beyond Algorithmic Data** | MHA & FFN | Magnitude Analysis | - | ICLR | 2023 | [Link](https://openreview.net/forum?id=zDiHoIWa0q1) |
| **Where to find Grokking in LLM Pretraining? Monitor Memorization-to-Generalization without Test** | MHA & FFN | Magnitude Analysis | - | ArXiv | 2025 | [Link](https://openreview.net/forum?id=cG1EbmWiSs) |
| **Grokking of implicit reasoning in transformers: A mechanistic journey to the edge of generalization** | MHA & FFN | Magnitude Analysis | - | NeurIPS | 2024 | [Link](https://proceedings.neurips.cc/paper_files/paper/2024/file/ad217e0c7fecc71bdf48660ad6714b07-Paper-Conference.pdf) |
| **Unified View of Grokking, Double Descent and Emergent Abilities: A Comprehensive Study on Algorithm Task** | MHA & FFN | Magnitude Analysis | - | COLM | 2024 | [Link](https://arxiv.org/pdf/2402.15175) |
| **Fine-Tuning is Subgraph Search: A New Lens on Learning Dynamics** | MHA & FFN | Circuit Discovery | Targeted Optimization | ArXiv | 2025 | [Link](https://www.arxiv.org/pdf/2502.06106) |
| **Constructive Circuit Amplification:Improving Math Reasoning in LLMS via Targeted Sub-Network Updates** | MHA & FFN | Circuit Discovery | Targeted Optimization | ArXiv | 2025 | [Link](https://arxiv.org/pdf/2512.16914) |
| **Interpretable sparse fine-tuning with TopKLoRA enables faithful circuit discovery** | SAE Feature | Circuit Discovery | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2610.32866) |
| **Steerable by Design: Conditional Pretraining for Robust Control of Language Models** | Residual Stream | Magnitude Analysis | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.32199) |
| **Distilling Model-Inherent Reasoning Circuit for Large Language Models** | MHA & FFN | Circuit Discovery | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2612.03091) |
| **ECS: Error-Clustered Steering for Post-Training Correction of Language Models** | Residual Stream | Magnitude Analysis | Targeted Optimization | AAAI | 2026 | [Link](https://arxiv.org/abs/2612.17915) |
| **Interpretability-Guided Layer Selection over Subspace Projection: SAEs as Stethoscopes, Not Scalpels, for Raw Task Vector Model Editing** | SAE Feature | Magnitude Analysis | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2605.28649) |
| **From Weights to Features: Sparse-Autoencoder-Guided Activation Regularization for Continual Learning in Large Language Models** | SAE Feature | Magnitude Analysis | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.26629) |
| **One Adapter Pair per Model: A Universal Activation Interface for Language Models** | Residual Stream | Probing | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2608.09521) |

#### Efficient Inference
| Paper | Object | Localizing Method | Steering Method | Venue | Year | Link |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| **TokenSkip: Controllable Chain-of-Thought Compression in LLMs** | Token Embedding | Magitude Analysis | Amplitude Manipulation | EMNLP | 2025 | [Link](https://aclanthology.org/2025.emnlp-main.165/) |
| **Generic Token Compression in Multimodal Large Language Models from an Explainability Perspective** | Token Embedding | Gradient Detection | Amplitude Manipulation | ArXiv | 2025 | [Link](https://arxiv.org/abs/2506.01097) |
| **Attention Score is not All You Need for Token Importance Indicator in KV Cache Reduction: Value Also Matters** | Token Embedding | Magnitude Analysis | Amplitude Manipulation | EMNLP | 2024 | [Link](https://aclanthology.org/2024.emnlp-main.1178/) |
| **Fit and prune: Fast and training-free visual token pruning for multi-modal large language models** | Token Embedding | Magnitude Analysis | Amplitude Manipulation | AAAI | 2025 | [Link](https://ojs.aaai.org/index.php/AAAI/article/view/34366) |
| **Zipcache: Accurate and efficient kv cache quantization with salient token identification** | Token Embedding | Magnitude Analysis | Amplitude Manipulation | NeurIPS | 2024 | [Link](https://proceedings.neurips.cc/paper_files/paper/2024/hash/7e57131fdeb815764434b65162c88895-Abstract-Conference.html) |
| **Pyramidkv: Dynamic kv cache compression based on pyramidal information funneling** | Token Embedding | Magnitude Analysis | Amplitude Manipulation | COLM | 2025 | [Link](https://openreview.net/forum?id=ayi7qezU87) |
| **What Layers When: Learning to Skip Compute in LLMs with Residual Gates** | Residual Stream | Magnitude Analysis | Amplitude Manipulation | ArXiv | 2025 | [Link](https://arxiv.org/abs/2510.13876) |
| **Accelerating Large Language Model Inference with Self-Supervised Early Exits** | Residual Stream | Probing | Amplitude Manipulation | ArXiv | 2024 | [Link](https://arxiv.org/abs/2407.21082) |
| **LayerSkip: Enabling Early Exit Inference and Self-Speculative Decoding** | Residual Stream | Probing | Amplitude Manipulation | ACL | 2024 | [Link](https://aclanthology.org/2024.acl-long.681/) |
| **HadSkip: Homotopic and Adaptive Layer Skipping of Pre-trained Language Models for Efficient Inference** | Residual Stream | Magnitude Analysis | Amplitude Manipulation | EMNLP | 2023 | [Link](https://aclanthology.org/2023.findings-emnlp.283/) |
| **Learning to Skip the Middle Layers of Transformers** | Residual Stream | Magnitude Analysis | Amplitude Manipulation | ArXiv | 2025 | [Link](https://arxiv.org/abs/2506.21103) |
| **ShortGPT: Layers in Large Language Models are More Redundant Than You Expect** | Residual Stream | Magnitude Analysis | Amplitude Manipulation | ACL | 2025 | [Link](https://aclanthology.org/2025.findings-acl.1035/) |
| **Layer-wise quantization: A pragmatic and effective method for quantizing llms beyond integer bit-levels** | Residual Stream | Magnitude Analysis | - | ArXiv | 2024 | [Link](https://arxiv.org/abs/2406.17415) |
| **Towards Superior Quantization Accuracy: A Layer-sensitive Approach** | Residual Stream | Magnitude Analysis | - | ArXiv | 2025 | [Link](https://arxiv.org/abs/2503.06518) |
| **Exploring Layer-wise Information Effectiveness for Post-Training Quantization in Small Language Models** | Residual Stream | Magnitude Analysis | - | ArXiv | 2025 | [Link](https://arxiv.org/abs/2508.03332) |
| **Mix-QViT: Mixed-precision vision transformer quantization driven by layer importance and quantization sensitivity** | Residual Stream | Gradient Detection | - | ArXiv | 2025 | [Link](https://arxiv.org/abs/2501.06357) |
| **Lsaq: Layer-specific adaptive quantization for large language model deployment** | Residual Stream | Vocab Projection | - | ArXiv | 2024 | [Link](https://arxiv.org/abs/2412.18135) |
| **Towards Building Efficient Sentence BERT Models using Layer Pruning** | Residual Stream | Causal Attribution | Amplitude Manipulation | ACL | 2024 | [Link](https://aclanthology.org/2024.paclic-1.68/) |
| **KVSink: Understanding and Enhancing the Preservation of Attention Sinks in KV Cache Quantization for LLMs** | MHA & FFN | Circuit Discovery | - | COLM | 2025 | [Link](https://openreview.net/forum?id=gIqb6zWZoO) |
| **Beyond Outliers: A Data-Free Layer-wise Mixed-Precision Quantization Approach Driven by Numerical and Structural Dual-Sensitivity** | MHA & FFN | Magnitude Analysis | - | ArXiv | 2026 | [Link](https://arxiv.org/abs/2603.17354) |
| **Massive activations in large language models** | MHA & FFN | Magnitude Analysis | - | NeurIPS | 2024 | [Link](https://openreview.net/forum?id=F7aAhfitX6) |
| **Systematic outliers in large language models** | MHA & FFN | Circuit Discovery | - | ICLR | 2025 | [Link](https://openreview.net/forum?id=rLX7Vyyzus) |
| **Quantizable Transformers: Removing Outliers by Helping Attention Heads Do Nothing** | MHA & FFN | Circuit Discovery | - | NeurIPS | 2023 | [Link](https://proceedings.neurips.cc/paper_files/paper/2023/hash/edbcb7583fd8921dad78adecfe06a99b-Abstract-Conference.html) |
| **RazorAttention: Efficient kv cache compression through retrieval heads** | MHA | Circuit Discovery | Amplitude Manipulation | ICLR | 2025 | [Link](https://iclr.cc/virtual/2025/poster/28028) |
| **DuoAttention: Efficient long-context llm inference with retrieval and streaming heads** | MHA | Circuit Discovery | Amplitude Manipulation | ICLR | 2025 | [Link](https://openreview.net/forum?id=cFu7ze7xUm) |
| **Unveiling visual perception in language models: An Attention head analysis approach** | MHA | Magnitude Analysis | - | CVPR | 2025 | [Link](https://openaccess.thecvf.com/content/CVPR2025/papers/Bi_Unveiling_Visual_Perception_in_Language_Models_An_Attention_Head_Analysis_CVPR_2025_paper.pdf) |
| **Fast and Low-Cost Genomic Foundation Models via Outlier Removal** | MHA | Magnitude Analysis | Amplitude Manipulation | ICML | 2025 | [Link](https://arxiv.org/abs/2505.00598) |
| **FROST: Filtering Reasoning Outliers with Attention for Efficient Reasoning** | MHA | Magnitude Analysis | Amplitude Manipulation | ICLR | 2026 | [Link](https://arxiv.org/abs/2601.19001) |
| **Rotatekv: Accurate and robust 2-bit kv cache quantization for llms via outlier-aware adaptive rotations** | MHA | Magnitude Analysis | Amplitude Manipulation | IJCAI | 2025 | [Link](https://www.ijcai.org/proceedings/2025/690) |
| **Efficient Streaming Language Models with Attention Sinks** | MHA | Magnitude Analysis | Amplitude Manipulation | ICLR | 2024 | [Link](https://openreview.net/forum?id=NG7sS51zVF) |
| **Unraveling babel: Exploring multilingual activation patterns within large language models** | Neuron | Magnitude Analysis | Amplitude Manipulation | ArXiv | 2024 | [Link](https://openreview.net/forum?id=nUtrPN0GHX) |
| **Neuron Specialization: Leveraging Intrinsic Task Modularity for Multilingual Machine Translation** | Neuron | Magnitude Analysis | - | EMNLP | 2024 | [Link](https://aclanthology.org/2024.emnlp-main.374/) |
| **The super weight in large language models** | FFN | Magnitude Analysis | Amplitude Manipulation | Arxiv | 2024 | [Link](https://arxiv.org/abs/2411.07191) |
| **Not all experts are equal: Efficient expert pruning and skipping for mixture-of-experts large language models** | FFN | Magnitude Analysis | Amplitude Manipulation | ACL | 2024 | [Link](https://aclanthology.org/2024.acl-long.334/) |
| **Unveiling super experts in mixture-of-experts large language models** | FFN | Magnitude Analysis | Amplitude Manipulation | ArXiv | 2025 | [Link](https://arxiv.org/abs/2507.23279) |
| **A Coin Flip Per Token: Bernoulli Sparse Steering of Large Language Models** | SAE Feature | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2607.05615) |
| **Reflection Steering: Disentangling Reflection from Reasoning in Activation Space for Token-Efficient Inference** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2608.25542) |
| **When Pruning Meets Interpretability: Preserving Sparse Autoencoder Robustness in LLMs** | SAE Feature | Magnitude Analysis | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2608.25941) |
| **What Survives Distillation? A Mechanistic Interpretability Study of GPT-2 and DistilGPT-2** | SAE Feature | Circuit Discovery | Targeted Optimization | ArXiv | 2026 | [Link](https://arxiv.org/abs/2610.37157) |
| **One Vector or Many? Clustered Optimal-Transport Steering under Quantization** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2610.40055) |
| **Learn the Effects, Not the Examples: Implicit ICL via Attention Patching** | MHA | Causal Attribution | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2611.30690) |
| **CompactSkills: From Textual Skills to Latent Steering for LLM Agents** | Residual Stream | Magnitude Analysis | Vector Arithmetic | ArXiv | 2026 | [Link](https://arxiv.org/abs/2612.07134) |
| **Stop Early, Spend Less: Hidden-State Probes as a Practical Recipe for Streaming Moderation of LLM Outputs** | Residual Stream | Probing | - | ArXiv | 2026 | [Link](https://arxiv.org/abs/2606.10487) |
| **Sparse Weight Decomposition for Efficient Circuit Extraction** | SAE Feature | Circuit Discovery | Amplitude Manipulation | ArXiv | 2026 | [Link](https://arxiv.org/abs/2608.03913) |
| **ActMap: Single-Pass Uncertainty Quantification from Generation-Time Activation Maps** | Residual Stream | Probing | - | ArXiv | 2026 | [Link](https://arxiv.org/abs/2609.11498) |
| **Reading Images Like Texts: Sequential Image Understanding in Vision-Language Models** | Residual Stream | Vocab Projection | - | ICLR | 2026 | [Link](https://arxiv.org/abs/2509.19191) |



## 🌟 Citation

If you find this survey or repository useful for your research, please cite:

```bibtex
@article{zhang2026locate,
  title={Locate, Steer, and Improve: A Practical Survey of Actionable Mechanistic Interpretability in Large Language Models},
  author={Zhang, Hengyuan and Zhang, Zhihao and Wang, Mingyang and Su, Zunhai and Wang, Yiwei and Wang, Qianli and Yuan, Shuzhou and Nie, Ercong and Duan, Xufeng and Xue, Qibo and others},
  journal={arXiv preprint arXiv:2601.14004},
  year={2026}
}
```

## 📧 Contact
Feel free to open an issue or contact us if you have any questions or want to include your work in this list!

Corresponding Author: Hengyuan Zhang (hengyuan.zhang88@gmail.com) and Zhihao Zhang (zhihaozhang017@gmail.com)
