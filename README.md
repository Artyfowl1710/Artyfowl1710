<div align="center">

<img src="./assets/banner.svg" width="100%" alt="Mihir Khatri — AI Research, Computer Vision, Backend Systems" />

<br/>

<a href="https://www.linkedin.com/in/mihir-khatri-bbb57a37a/"><img src="https://img.shields.io/badge/LinkedIn-0A0E14?style=flat-square&logo=linkedin&logoColor=FF8A3D" /></a>
<a href="https://www.kaggle.com/mihirkhatri1710"><img src="https://img.shields.io/badge/Kaggle-0A0E14?style=flat-square&logo=kaggle&logoColor=FF8A3D" /></a>
<a href="https://leetcode.com/u/fowl1710/"><img src="https://img.shields.io/badge/LeetCode-0A0E14?style=flat-square&logo=leetcode&logoColor=FF8A3D" /></a>
<a href="https://orcid.org/0009-0004-9166-6891"><img src="https://img.shields.io/badge/ORCID-0A0E14?style=flat-square&logo=orcid&logoColor=FF8A3D" /></a>
<a href="https://substack.com/@arty1710"><img src="https://img.shields.io/badge/Substack-0A0E14?style=flat-square&logo=substack&logoColor=FF8A3D" /></a>
<a href="mailto:khatrimihir672@gmail.com"><img src="https://img.shields.io/badge/Email-0A0E14?style=flat-square&logo=gmail&logoColor=FF8A3D" /></a>
<a href="https://artyfowl1710.github.io/resume.pdf"><img src="https://img.shields.io/badge/Resume-0A0E14?style=flat-square&logo=readdotcv&logoColor=FF8A3D" /></a>

</div>

<br/>

## About

I'm a Computer Science student at **Sardar Patel Institute of Technology, Mumbai**, working across LLM inference efficiency, computer vision, and agentic systems. I care about the mechanics underneath the model — sparse sampling, attention geometry, agent orchestration, and where a system quietly breaks.

Published independent researcher (**Ro-SVD**, Zenodo 2026). Currently building **Zenso**, a video engagement analytics platform, and **Sentinel**, a multi-agent LLM red-teaming harness.

```text
research(x)  ≈  the same math that governs chips, choices, cities, and careers
              — applied wherever it's actually useful.
```

<br/>

## Publication

<table>
<tr><td>

### Ro-SVD: Position-Aware SVD Compression of KV Caches in GQA Models
*Zenodo, May 2026*

Online activation-level KV cache compression using position-aware truncated SVD on pre-RoPE key tensors in Grouped-Query Attention architectures.

- Evaluated across **1,602 samples** on all 16 LongBench subsets, Qwen2.5-7B-Instruct, 4-bit NF4 quantisation, dual NVIDIA T4 GPUs
- **73.91% win rate on ROUGE-L** against the uncompressed baseline while cutting KV-cache memory by **35.1%**
- Adaptive staircase rank allocation with per-head energy thresholding for high-entropy attention heads
- Custom CUDA de-rotation kernel with cuBLAS SGEMM batched low-rank projection; randomised SVD path reducing complexity from O(Thd²) to O(Thr log r)

`CUDA` `cuBLAS` `Attention Mechanisms` `Inference Efficiency`
[→ code & implementation](https://github.com/Artyfowl1710/Ro-SVD-Position-Aware-SVD-Compression-of-KV-Caches-in-Grouped-Query-Attention-Model)

</td></tr>
</table>

<br/>

## Research

<img src="./assets/research-timeline.svg" width="100%" alt="Research timeline" />

<table>
<tr>
<td width="50%" valign="top">

### Zenso — Neural Engagement Analytics
Video engagement analytics platform. E(t) engagement scoring with hemodynamic lag correction, six-module LangGraph agent architecture, sparse-frame sampling (16 frames holds >0.99 Pearson r vs. full density at 7.5x speedup).

`LangGraph` `PyTorch` `FastAPI`
<br/>*In active development — private (Kaggle/local) pending IP protection*

</td>
<td width="50%" valign="top">

### Sentinel — Cross-Modal LLM Red-Teaming
Multi-agent harness (LangGraph + OpenRouter/NVIDIA NIM) probing LLMs across five attack categories, with a cross-modal extension measuring how jailbreak success shifts across text, image, and video delivery — the "modality gap."

`LangGraph` `AI Safety` `Multi-Agent`
<br/>*In active development — private (Kaggle/local) pending IP protection*

</td>
</tr>
</table>

<br/>

## Featured Projects

<table>
<tr>
<td width="33%" valign="top">

**[SkillFlow AI](https://skill-flow-ai.netlify.app/)**
Agentic peer skill-bartering platform built for the JPMC Agastya Foundation. Autonomous matching between learners and mentors, no manual moderation.

`FastAPI` `Full-Stack` `Agentic`
<br/>[Live app ↗](https://skill-flow-ai.netlify.app/) · [Code ↗](https://github.com/Artyfowl1710/skill-flow)
<br/>Status: **Deployed**

</td>
<td width="33%" valign="top">

**CivicFlow**
Automated form discovery and filling agent using LangGraph, Playwright, and Claude Vision, with an RL feedback loop for adaptive form handling.

`LangGraph` `Playwright` `Claude Vision`
<br/>Status: **Complete**

</td>
<td width="33%" valign="top">

**Automated Form-Filling Agent**
LLM agent that parses a target form's structure and generates Selenium automation to autofill it from a stored user profile. Built for FAR AWAY 2026.

`LangGraph` `Selenium`
<br/>[Code ↗](https://github.com/kaival775/faraway-hack)
<br/>Status: **Complete**

</td>
</tr>
<tr>
<td width="33%" valign="top">

**Mineguard — YOLO Rockfall Detection**
Safety-critical rockfall detection on limited annotated datasets; precision-recall analysis across IoU thresholds.

`YOLO` `Computer Vision`
<br/>[Code ↗](https://github.com/Artyfowl1710/mineguard)
<br/>Status: **Complete**

</td>
<td width="33%" valign="top">

**Willovate Talent Hunt**
Production-grade ML service shipped under hackathon time constraints.

`FastAPI` `Docker`
<br/>[Code ↗](https://github.com/Artyfowl1710/willovate-talent-hunt)
<br/>Status: **Complete**

</td>
<td width="33%" valign="top">

**Transformer From Scratch**
Multi-head self-attention, causal masking, positional encoding, and autoregressive decoding implemented from first principles.

`PyTorch`
<br/>Status: **Complete**

</td>
</tr>
</table>

<br/>

## Industry Experience

**AI/ML Intern — Daten & Wissen Pvt. Ltd.** · 2025
Fine-tuned PaddleOCR models for license plate detection and recognition (~88% end-to-end accuracy); evaluated U-Net/SAM/ResNet segmentation backbones for production latency–accuracy trade-offs; ran Optuna hyperparameter sweeps.

<br/>

## Certifications

- Hugging Face — Agents Course, Unit 1 Fundamentals Certificate
- Hugging Face — NLP Course Certificate
- Google Cloud Skills Boost — Agent Fundamentals
- Google Cloud Skills Boost — Use Machine Learning APIs on Google Cloud (skill badge)
- NVIDIA Deep Learning Institute — Agentic AI Explained
- Docker Essentials: Container Networking

<br/>

## Tech Stack

<div align="center">

**Languages**
<br/>
<img src="https://skillicons.dev/icons?i=python,cpp,java,c,js" />

**AI / ML**
<br/>
<img src="https://skillicons.dev/icons?i=pytorch,tensorflow,opencv" />

**Backend**
<br/>
<img src="https://skillicons.dev/icons?i=fastapi,docker,redis,linux" />

**Data**
<br/>
<img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb" />

**Cloud & Tools**
<br/>
<img src="https://skillicons.dev/icons?i=aws,gcp,git,vscode" />

</div>

<br/>

## Stats

<div align="center">
<img height="165" src="https://github-readme-stats.vercel.app/api?username=Artyfowl1710&show_icons=true&theme=dark&hide_border=true&bg_color=0A0E14&title_color=FF8A3D&icon_color=FF8A3D&text_color=C7CCD6" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Artyfowl1710&layout=compact&theme=dark&hide_border=true&bg_color=0A0E14&title_color=FF8A3D&text_color=C7CCD6" />
<br/>
<img src="https://streak-stats.demolab.com/?user=Artyfowl1710&theme=dark&hide_border=true&background=0A0E14&ring=FF8A3D&fire=FF8A3D&currStreakLabel=FF8A3D" />
</div>

<div align="center">
<img src="./assets/snake.svg" width="100%" alt="Contribution snake" />
</div>

<sub align="center">Snake animation generated automatically from contribution history — see <code>.github/workflows/snake.yml</code>.</sub>

<br/><br/>

## Latest from Gradient: Weight & Meaning

<!-- SUBSTACK-POSTS:START -->
- Latest posts sync automatically via `.github/workflows/latest_articles.yml` — run the workflow once after setup to populate this section.
<!-- SUBSTACK-POSTS:END -->

<br/>

## Roadmap

- [ ] Publish Sentinel's modality-gap results as a public benchmark
- [ ] Ship Zenso beta to first external users
- [ ] Extend Ro-SVD to adaptive-rank compression
- [ ] Cross the 20-post mark on Gradient: Weight & Meaning

<br/>

## Contact

<div align="center">

<a href="https://github.com/Artyfowl1710"><img src="https://img.shields.io/badge/GitHub-Artyfowl1710-0A0E14?style=for-the-badge&logo=github&logoColor=FF8A3D" /></a>
<a href="https://www.linkedin.com/in/mihir-khatri-bbb57a37a/"><img src="https://img.shields.io/badge/LinkedIn-Mihir_Khatri-0A0E14?style=for-the-badge&logo=linkedin&logoColor=FF8A3D" /></a>
<a href="mailto:khatrimihir672@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-0A0E14?style=for-the-badge&logo=gmail&logoColor=FF8A3D" /></a>

<br/><br/>

<sub>Portfolio: <a href="https://artyfowl1710.github.io">artyfowl1710.github.io</a></sub>

</div>
