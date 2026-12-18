<div align="center">
  <a href="https://artyfowl1710.github.io/">
    <img src="./assets/hero_banner.svg" alt="Mihir Khatri - LLM Inference Systems, Safe Reinforcement Learning, Local-First Agentic Software" width="100%" />
  </a>
</div>

<p align="center">
  <a href="https://artyfowl1710.github.io/"><b>Portfolio</b></a> ·
  <a href="https://x.com/theeternity1710"><b>X (@theeternity1710)</b></a> ·
  <a href="https://www.origolabs.in/"><b>Indra (origolabs.in)</b></a> ·
  <a href="https://www.linkedin.com/in/mihir-khatri-bbb57a37a/"><b>LinkedIn</b></a> ·
  <a href="https://orcid.org/0009-0004-9166-6891"><b>ORCID</b></a> ·
  <a href="https://www.kaggle.com/mihirkhatri1710"><b>Kaggle</b></a>
</p>

<br />

<div align="center">
  <img src="./assets/research_telemetry.svg" alt="Research and Systems Telemetry: Ro-SVD, Indra, and Pathwise Safe RL" width="100%" />
</div>

<br />

Third-year B.Tech Computer Science undergraduate at **Sardar Patel Institute of Technology (SPIT), Mumbai** (CGPA 9.4/10). Building **Indra (Origo Labs)**, an MIT-licensed local-first AI workstation for Windows, while conducting research at **IIITDM Kancheepuram** and **IIT Jodhpur**.

## Flagship Project: Indra (Origo Labs)

[**Indra**](https://github.com/Artyfowl1710/indra_Origo-Labs) is an MIT-licensed, local-first Windows x64 AI workstation (`v1.8.0-rc.1`) built for the Meta Global AI Developer Hackathon (2026) and active open-source development.

* **Core Architecture:** Project-scoped local document indexing and retrieval, hosted and local model server connections (Ollama, `llama.cpp`, vLLM), human-in-the-loop approval gates, inspectable file diffs, signed audit records, and Docker Desktop sandbox execution.
* **Terminal-Bench 2.0 (Stage 2):** 50.0% (5/10) resolve rate vs 40.0% (4/10) baseline on Harbor `v0.28.0` using a free-tier model, solving 2/3 hard tasks (`fix-code-vulnerability`, `configure-git-webserver`).
* **Links:** [Website](https://www.origolabs.in/) · [Repository](https://github.com/Artyfowl1710/indra_Origo-Labs) · [Handbook](https://artyfowl1710.github.io/indra_Origo-Labs/) · [3-Min Demo](https://youtu.be/VaGPMDl_C1Q) · [FOSS United Manifest](https://fossunited.org/grants/directory/mihir_khatri)

## Research & Publications

| Paper | Venue & Status | Key Result |
| ----- | ----- | ----- |
| [**Ro-SVD: Position-Aware Low-Rank Compression of the KV Cache in Grouped-Query Attention Language Models**](https://github.com/Artyfowl1710/Ro-SVD-Position-Aware-SVD-Compression-of-KV-Caches-in-Grouped-Query-Attention-Model) | **RAIT (Accepted)** · First Author | Pre-RoPE thin SVD with three-zone depth rank schedule and per-head Frobenius energy gate on Qwen2.5-7B-Instruct (NF4). Analytic storage ratios 1.23x-1.54x across 11 configs (1.53x max full coverage; byte check within 0.005 MiB); +0.0097 paired ROUGE-L vs Base across 1,539 LongBench evaluations (73.7% wins+ties); +0.0199 over Std SVD on `gov_report` (10/10 prompts, Holm `p=0.031`). |
| **Pathwise Safe Reinforcement Learning under Non-Smooth Polyhedral Constraints** | **IEEE Transactions on Power Systems (Q1)** · First Author, Under Review (Oct 2026) | EV charging safe-RL on IEEE 33-bus feeder (Caltech/JPL ACN-Data); 4.6-5.5% cost reduction at JPL, 1.0-1.9% at Caltech, 0 AC violations in reported learned-policy runs. |

## Open Source Contributions

| Repository | PR / Status | Area |
| ----- | ----- | ----- |
| **GitNexus** | `#4164` · **Merged** | Developer Tooling |
| **PostHog Python** | `#1261` · **Merged** | Analytics SDK |
| **CVXPY** | `#3630` · **Merged** | Convex Optimization |
| **ML4SCI / Qdrant FastEmbed / OpenVINO GenAI / FurlPay** | **5 Open PRs** | Scientific ML, Embeddings, Inference, OSS |

## Experience

* **Research Intern, IIITDM Kancheepuram** *(Prof. Rajesh Kolluri · Sep 2026 - Present)*: Differentiable residual-Dyna world model for safe vehicle-to-grid (V2G) control combining analytical AC power flow, learned residual dynamics, QP safety projection, and FedProx personalization.
* **Research Intern, IIT Jodhpur** *(Prof. Deeksha Varshney · Sep 2026 - Present)*: Equal contributor on hypothesis design, experiments, and evaluation of multilingual distilled small language models extending Microsoft's Phi family.
* **AI/ML Intern, Daten & Wissen Pvt. Ltd.** *(Thane · 2025)*: Fine-tuned PaddleOCR for license-plate detection and recognition (~88% end-to-end accuracy on 1,000 test images); benchmarked U-Net, SAM, and ResNet; ran Optuna hyperparameter sweeps.

## Selected Projects

| Project | Focus | Highlights |
| ----- | ----- | ----- |
| **Sentinel** | Multi-Agent Red-Teaming | LangGraph, OpenRouter, and NVIDIA NIM harness for text, image, and video probes across 5 attack categories; McNemar and Wilcoxon evaluation |
| **ZENSO** | Video Engagement ML | Lead ML Developer; ablation achieved Pearson r > 0.99 with 16 frames and 7.5x inference speedup |
| [**SkillFlow AI**](https://github.com/Artyfowl1710/skill-flow) | Agentic Platform | Peer skill-bartering platform built for the JPMC Agastya Foundation |
| **CivicFlow / FAR AWAY** | Browser Agents | Agentic form discovery and automation with LangGraph, Playwright, and Selenium |
| [**Setu**](https://github.com/Artyfowl1710/bitchat_setu) | Mesh Networking | Offline Bluetooth-mesh SOS messaging app in Kotlin |
| [**Mineguard**](https://github.com/Artyfowl1710/mineguard) | Computer Vision | YOLO-based rockfall detection evaluated across IoU thresholds |
| **Transformer From Scratch** | Deep Learning | First-principles PyTorch multi-head self-attention, causal masking, and decoding |

## Stack & Recognition

* **Languages:** Python, C/C++, CUDA, TypeScript, Java, SQL
* **ML & Systems:** PyTorch, Triton, cuBLAS, vLLM, Hugging Face, LoRA/PEFT, 4-bit quantization, ONNX Runtime, TensorFlow, FastAPI, Docker, React
* **Agents & Eval:** LangGraph, tool calling, multi-agent orchestration, Playwright, Selenium, LongBench, statistical testing, Optuna
* **Competitions & Leadership:** Kaggle IMAGINE MEG Decoding (Rank 47/176), Meta Global AI Developer Hackathon (Indra), Smart India Hackathon 2026 (qualified SPIT internal rounds), Amazon ML Challenge, SPIT Chess Champion (FIDE 1700), JPMC Agastya volunteer mentor
* **Contact:** `khatrimihir672@gmail.com` · [X @theeternity1710](https://x.com/theeternity1710) · [artyfowl1710.github.io](https://artyfowl1710.github.io/)
