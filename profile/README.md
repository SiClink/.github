<h1 align="center">SiClink</h1>

<p align="center"><strong>English</strong> | <a href="./README.zh-CN.md">简体中文</a></p>

<p align="center">
  <strong>Open neural data. Build brain-machine intelligence.</strong>
</p>

<p align="center">
  SiClink builds infrastructure for invasive brain-computer interfaces—opening high-throughput neural datasets, reproducible decoding benchmarks, and reference baselines that connect cortical signals with silicon intelligence.
</p>

<p align="center">
  <a href="https://huggingface.co/datasets/SiClink/mouse-visual-cortex-spiking-responses-to-chinese-characters">
    <img alt="Dataset on Hugging Face" src="https://img.shields.io/badge/dataset-Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=111827">
  </a>
  <a href="https://www.kaggle.com/competitions/siclink-mouse-visual-reconstruction-bci-challenge">
    <img alt="Challenge on Kaggle" src="https://img.shields.io/badge/challenge-Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=FFFFFF">
  </a>
  <img alt="Focus: Invasive BCI" src="https://img.shields.io/badge/focus-invasive%20BCI-111827?style=flat-square">
  <img alt="Domain: Visual Decoding" src="https://img.shields.io/badge/domain-visual%20decoding-16A34A?style=flat-square">
</p>

<p align="center">
  <img src="assets/SiClink-framework.jpg" alt="SiClink invasive BCI framework" width="920">
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#releases">Releases</a> ·
  <a href="#research">Research</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#community">Community</a>
</p>

<a id="overview"></a>

## ✨ Overview

SiClink builds the information I/O layer for invasive neural interfaces and founded the **Open Visual BCI Community (OVBC)**, starting with **visual decoding and reconstruction**—a high-bandwidth, quantifiable domain that naturally connects neuroscience and modern AI.

High-quality invasive neural recordings remain costly to collect and rarely shared, keeping most AI researchers, vision scientists, and systems engineers distant from real cortical signals. Going beyond data sharing toward **shaping research together**, we open invasive visual cortex datasets, experimental paradigms, and reproducible baselines so researchers—even without their own neuroscience labs—can ask real scientific questions, test new methods, and co-design future datasets with the global community.

| 🧬 Invasive Neural Data | 👁️ Visual Decoding &amp; Reconstruction | 🤝 Open Benchmarks &amp; Co-Creation |
| --- | --- | --- |
| High-throughput spiking recordings with single-neuron, millisecond resolution and multi-day tracking from flexible microelectrode arrays. | Quantifiable visual tasks spanning encoding, decoding, reconstruction, real-time systems, and future stimulation. | Reproducible splits, open baselines, and transparent experimental paradigms built with the global research community. |

<a id="releases"></a>

## 🚀 Releases

Public datasets, active benchmarks, and reference repositories currently available from SiClink:

| Resource | Scope | Platform | Status |
| --- | --- | --- | --- |
| [**Mouse Visual Cortex Spiking Dataset (v1)**](https://huggingface.co/datasets/SiClink/mouse-visual-cortex-spiking-responses-to-chinese-characters) | Invasive 128-channel mouse visual cortex spiking recordings under Chinese character visual stimuli. | Hugging Face | <img alt="Live" src="https://img.shields.io/badge/status-live-16A34A?style=flat-square"> |
| [**Mouse Visual Reconstruction BCI Challenge**](https://www.kaggle.com/competitions/siclink-mouse-visual-reconstruction-bci-challenge) | Public three-task benchmark evaluating **unseen character reconstruction**, **cross-day generalization**, and **single-trial decoding**. | Kaggle | <img alt="Active" src="https://img.shields.io/badge/status-active-0B5FFF?style=flat-square"> |
| [**SiClink/mouse-visual-reconstruction-baseline**](https://github.com/SiClink/mouse-visual-reconstruction-baseline) | Official baseline implementation, data loading, and [evaluation criteria (`SCORING.md`)](https://github.com/SiClink/mouse-visual-reconstruction-baseline/blob/main/SCORING.md) for the visual reconstruction benchmark. | GitHub | <img alt="Live" src="https://img.shields.io/badge/status-live-16A34A?style=flat-square"> |
| [**SiClink/neural-to-image-retrieval**](https://github.com/SiClink/neural-to-image-retrieval) | Early neural-to-image retrieval work on public recordings, iterating toward SiClink's invasive visual cortex datasets. | GitHub | <img alt="Iterating" src="https://img.shields.io/badge/status-iterating-F59E0B?style=flat-square"> |

<a id="research"></a>

## 🧭 Research Framework

Our open visual BCI research advances across four core scientific and engineering stages:

| Stage | Core Problems | Data &amp; Paradigm Focus | Status |
| --- | --- | --- | --- |
| **1. Controlled Reconstruction &amp; Generalization** | Reconstructing unseen visual structures, overcoming cross-day representational drift, and decoding from single-trial low-SNR spikes. | Invasive 128-ch mouse visual cortex recordings; controlled character stimuli across unseen, cross-day, and single-trial splits. | <img alt="Live" src="https://img.shields.io/badge/stage-live-16A34A?style=flat-square"> |
| **2. Complex &amp; Dynamic Visual Encoding / Decoding** | Bidirectional mapping on natural images and dynamic video sequences, temporal dynamics modeling, and cross-subject alignment. | Natural image &amp; video visual stimuli, expanded multi-day longitudinal cohorts, and unified encoding/decoding benchmarks. | <img alt="Next" src="https://img.shields.io/badge/stage-next-0B5FFF?style=flat-square"> |
| **3. Low-Latency Online Systems** | Streaming neural decoding under strict latency constraints, online spike sorting and feature stability, and real-time validation. | Continuous streaming recordings, online sorting research previews, and latency-aware online decoding benchmarks. | <img alt="Planned" src="https://img.shields.io/badge/stage-planned-6366F1?style=flat-square"> |
| **4. Bidirectional Writing &amp; Behavioral Validation** | Stimulation-response modeling, stimulation pattern control, and perceptual verification in closed loop. | Stimulation-response datasets and behavioral paradigms—*readout first, strictly safety-gated; public tracks open only after reproducible behavioral &amp; safety validation.* | <img alt="Exploring" src="https://img.shields.io/badge/stage-exploring-6B7280?style=flat-square"> |

> **Evaluation Principles:** Leakage-free data splits, reproducible open baselines, and explicit control comparisons so progress reflects genuine neural information decoding rather than dataset shortcuts.

<a id="roadmap"></a>

## 🗺️ Roadmap

Datasets and benchmarks are released iteratively on an ongoing quarterly cadence, evolving alongside experimental validation and community feedback:

| Horizon | Releases &amp; Direction | Data Release Plan | Status |
| --- | --- | --- | --- |
| **Now** | **Mouse Visual Cortex Dataset v1 &amp; Reconstruction Benchmark** — 128-channel invasive visual cortex recordings, controlled character stimuli, three-task Kaggle challenge, and reference baseline. | **From Q4 2026:** Mouse visual cortex recordings. [The first batch is available](https://huggingface.co/datasets/SiClink/mouse-visual-cortex-spiking-responses-to-chinese-characters). | <img alt="Live" src="https://img.shields.io/badge/status-live-16A34A?style=flat-square"> |
| **Next** | **Dynamic Visual &amp; Real-Time Decoding** — Expanding toward dynamic video and natural visual stimuli, latency-aware real-time decoding benchmarks, longer multi-day tracking, and updated baselines on SiClink datasets. | **From Q2 2027:** We plan to release mouse visual cortex stimulation data in stages. | <img alt="Next" src="https://img.shields.io/badge/status-next-0B5FFF?style=flat-square"> |
| **Upcoming** | **Higher-Channel Scaling &amp; Online Sorting Preview** — Scaling recording throughput and multi-subject cohorts alongside experimental online spike sorting and streaming neural feature previews. | **From Q3 2027:** We plan to release macaque visual cortex recordings in stages. | <img alt="Planned" src="https://img.shields.io/badge/status-planned-6366F1?style=flat-square"> |
| **Long-Term** | **Cross-Species (NHP) &amp; Bidirectional Closed-Loop** — Invasive non-human primate visual cortex recordings, cross-species neural representation transfer, and safety-gated stimulation-response &amp; behavioral validation benchmarks. | **From 2028:** We plan to release macaque visual cortex stimulation data in stages. | <img alt="Exploring" src="https://img.shields.io/badge/status-exploring-6B7280?style=flat-square"> |

<a id="community"></a>

## 🤝 Community &amp; Co-Creation (OVBC)

Through the **Open Visual BCI Community (OVBC)**, GitHub serves as our central hub for open proposals, benchmarks, and shared outputs. We welcome AI and vision developers, neuroscientists, systems engineers, and independent researchers worldwide.

| Channel | Scope | Link |
| --- | --- | --- |
| **Research Proposals (RFC)** | Propose research questions, experimental paradigms, or data collection needs | [GitHub Discussions · Ideas](https://github.com/orgs/SiClink/discussions/categories/ideas) |
| **Research Showcase** | Share papers, technical reports, open models, and application demos | [GitHub Discussions · Show &amp; Tell](https://github.com/orgs/SiClink/discussions/categories/show-and-tell) |
| **Benchmarks &amp; Code** | Baseline PRs, reproducibility notes, and [evaluation criteria (`SCORING.md`)](https://github.com/SiClink/mouse-visual-reconstruction-baseline/blob/main/SCORING.md) | [mouse-visual-reconstruction-baseline](https://github.com/SiClink/mouse-visual-reconstruction-baseline) |
| **Challenge Discussions** | Competition rules, technical Q&amp;A, and community solutions | [Join Kaggle Discussion](https://www.kaggle.com/competitions/siclink-mouse-visual-reconstruction-bci-challenge/discussion) |
| **Datasets &amp; Collaboration** | Dataset downloads &amp; Data Cards on [Hugging Face](https://huggingface.co/datasets/SiClink/mouse-visual-cortex-spiking-responses-to-chinese-characters); direct inquiries | [algorithms@siclink.com](mailto:algorithms@siclink.com) |

### How We Co-Create

- **Open Proposals &amp; Transparent Review:** Community members can submit research or data requests via public RFCs in [Ideas](https://github.com/orgs/SiClink/discussions/categories/ideas); SiClink evaluates scientific value and experimental feasibility and shares public feedback and progress updates directly in the thread.
- **Tailored Data &amp; Joint Research:** Promising community proposals may be selected for tailored neural data collection, joint experimental studies, and co-authored publications.
- **Recognition &amp; Shared Governance:** Outstanding analyses, models, and reproductions are credited in release notes and featured through official channels; sustained contributors are invited to help shape evaluation standards, research priorities, and community maintenance.

### Licensing, IP &amp; Ethics

- **Data, Code &amp; Independent IP:** Researchers retain full intellectual property rights to their independent work (ownership and authorship for joint studies are agreed upfront). Open datasets prioritize **non-commercial scientific research**, with specific terms and citation guidelines documented in each dataset's Data Card; code repositories follow their respective open-source licenses.
- **Responsible Openness:** All animal experiments comply with formal ethics approval and animal welfare requirements prior to release. Bidirectional stimulation protocols remain strictly safety-gated until backed by reproducible behavioral and safety evidence.
