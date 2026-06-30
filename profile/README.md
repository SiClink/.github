<h1 align="center">SiClink</h1>

<p align="center">
  <strong>Open neural data. Build brain-machine intelligence.</strong>
</p>

<p align="center">
  SiClink builds infrastructure for invasive brain-computer interfaces, with a focus on high-throughput neural data, neural I/O, and decoding systems that connect cortical signals with silicon intelligence.
</p>

<p align="center">
  <a href="https://github.com/SiClink/neural-to-image-retrieval">
    <img alt="First open-source release" src="https://img.shields.io/badge/first%20release-neural--to--image%20retrieval-0B5FFF?style=flat-square">
  </a>
  <img alt="Focus: invasive BCI" src="https://img.shields.io/badge/focus-invasive%20BCI-111827?style=flat-square">
  <img alt="Domain: visual decoding" src="https://img.shields.io/badge/domain-visual%20decoding-16A34A?style=flat-square">
  <img alt="Status: roadmap opening" src="https://img.shields.io/badge/status-roadmap%20opening-F59E0B?style=flat-square">
</p>

<p align="center">
  <img src="assets/SiClink-framework.png" alt="SiClink invasive BCI I/O framework" width="920">
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#stack">Stack</a> ·
  <a href="#first-release">First Release</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#contributing">Contributing</a>
</p>

<a id="overview"></a>

## ✨ Overview

SiClink is a BCI infrastructure company building the information I/O layer for invasive neural interfaces. Our open-source work starts with visual decoding: neural-to-image retrieval from invasive mouse visual cortex recordings.

We are gradually releasing tools, benchmarks, baselines, and evaluation workflows that make invasive neural data easier to process, compare, and build on.

| 🧬 Neural data I/O | 👁️ Visual decoding | 🧪 Open benchmarks |
| --- | --- | --- |
| Structured pipelines for invasive neural recordings and experiment data flow. | Retrieval, matching, and future reconstruction from cortical visual signals. | Reproducible splits, metrics, baselines, leaderboards, and evaluation workflows. |

<a id="stack"></a>

## 🧩 Stack

| Layer | What it enables | Direction |
| --- | --- | --- |
| 🧠 Invasive neural interface | High-bandwidth access to cortical signals | Record |
| 🔌 Neural data I/O | Structured ingestion, preprocessing, and experiment data flow | Stream |
| 🧬 Neural representation | Feature learning and signal representations for downstream tasks | Learn |
| 📊 Decoding benchmarks | Standardized tasks, splits, metrics, and reproducible evaluation | Compare |
| 🖼️ Visual reconstruction | Retrieval, image matching, and future reconstruction workflows | Decode |
| ⚡ Closed-loop validation | Latency-aware systems for online neural decoding research | Validate |

<a id="first-release"></a>

## 🚀 First Open-Source Release

| Repository | Focus | Status |
| --- | --- | --- |
| [**SiClink/neural-to-image-retrieval**](https://github.com/SiClink/neural-to-image-retrieval) | Neural-to-image retrieval for visual decoding from invasive mouse visual cortex recordings. | <img alt="Opening" src="https://img.shields.io/badge/status-opening-0B5FFF?style=flat-square"> |

This repository is the first public entry point in SiClink's visual decoding roadmap. More modules will follow as the stack matures.

<a id="roadmap"></a>

## 🗺️ Roadmap

| Release | Scope | Status |
| --- | --- | --- |
| Visual Stimulus Retrieval from Neural Signals | Match invasive mouse visual cortex recordings to candidate visual stimuli. | <img alt="Opening" src="https://img.shields.io/badge/status-opening-0B5FFF?style=flat-square"> |
| Spike Sorting and Online Sorting Research Preview | Experimental sorting pipelines for spikes, MUA, and feature confidence estimates from broadband invasive recordings. | <img alt="Planned" src="https://img.shields.io/badge/status-planned-16A34A?style=flat-square"> |
| Mouse Visual Decoding Benchmark, MouseVDB v1 | Offline benchmark with standardized splits, metrics, and evaluation scripts. | <img alt="Planned" src="https://img.shields.io/badge/status-planned-16A34A?style=flat-square"> |
| MouseVDB Leaderboard Beta | Reference evaluation workflow and beta leaderboard for comparing visual decoding methods. | <img alt="Planned" src="https://img.shields.io/badge/status-planned-16A34A?style=flat-square"> |
| Non-Human Primate Offline Visual Decoding Benchmark v1 | Offline visual decoding benchmark for invasive non-human primate recordings. | <img alt="Future" src="https://img.shields.io/badge/status-future-6B7280?style=flat-square"> |
| Mouse Visual Reconstruction Benchmark v1 | Benchmark for image and video reconstruction from mouse visual cortex recordings. | <img alt="Future" src="https://img.shields.io/badge/status-future-6B7280?style=flat-square"> |
| Mouse Real-Time Visual Decoding Benchmark v1 | Latency-aware benchmark for online decoding from streaming mouse recordings. | <img alt="Future" src="https://img.shields.io/badge/status-future-6B7280?style=flat-square"> |
| Non-Human Primate Visual Reconstruction Benchmark v1 | Benchmark for image and video reconstruction from invasive non-human primate recordings. | <img alt="Future" src="https://img.shields.io/badge/status-future-6B7280?style=flat-square"> |
| Non-Human Primate Real-Time Visual Decoding Benchmark v1 | Latency-aware benchmark for online decoding from streaming non-human primate recordings. | <img alt="Future" src="https://img.shields.io/badge/status-future-6B7280?style=flat-square"> |
| 🧠 More on the Way 💡 | New benchmarks, datasets, and tools coming. Stay tuned for the next release. 🚀 | <img alt="Ongoing" src="https://img.shields.io/badge/status-ongoing-F59E0B?style=flat-square"> |

<a id="contributing"></a>

## 🤝 Contributing

We welcome developers and researchers working on invasive neural data, visual decoding, retrieval systems, neural representation learning, and BCI infrastructure.

The best starting point is [SiClink/neural-to-image-retrieval](https://github.com/SiClink/neural-to-image-retrieval). Current areas where contributions are especially useful:

- Reproducing neural-to-image retrieval experiments and sharing reproducibility notes.
- Improving data loading, preprocessing, and benchmark scripts for public datasets.
- Adding baselines for neural representation learning, retrieval, and evaluation.
- Improving documentation, tutorials, examples, and experiment notes.
- Discussing benchmark design, leaderboard tools, train/test splits, and future dataset releases through issues.

For algorithm collaboration, dataset inquiries, or benchmark discussions, contact us at [algorithms@siclink.com](mailto:algorithms@siclink.com).
