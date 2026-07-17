<div align="center">

<img src="./assets/banner.svg" width="100%" alt="Mihir Khatri — AI Research, Computer Vision, Backend Systems" />

<br/>

<a href="https://www.linkedin.com/in/mihir-khatri-bbb57a37a/"><img src="https://img.shields.io/badge/LinkedIn-0A0E14?style=flat-square&logo=linkedin&logoColor=FF8A3D" /></a>
<a href="https://www.kaggle.com/mihirkhatri1710"><img src="https://img.shields.io/badge/Kaggle-0A0E14?style=flat-square&logo=kaggle&logoColor=FF8A3D" /></a>
<a href="https://leetcode.com/u/fowl1710/"><img src="https://img.shields.io/badge/LeetCode-0A0E14?style=flat-square&logo=leetcode&logoColor=FF8A3D" /></a>
<a href="https://substack.com/@arty1710"><img src="https://img.shields.io/badge/Substack-0A0E14?style=flat-square&logo=substack&logoColor=FF8A3D" /></a>
<a href="mailto:khatrimihir672@gmail.com"><img src="https://img.shields.io/badge/Email-0A0E14?style=flat-square&logo=gmail&logoColor=FF8A3D" /></a>

</div>

<br/>

## About

I'm a Computer Science student at **Sardar Patel Institute of Technology, Mumbai**, working across computer vision, LLM systems, and applied research. I care about the mechanics underneath the model — sparse sampling, attention geometry, agent orchestration, and where a system quietly breaks.

Currently building **[Zenso](#zenso)**, a video engagement analytics platform, and **Sentinel**, a multi-agent LLM red-teaming harness. Most of what I ship starts as a Kaggle notebook and ends as something with an API.

```text
research(x)  ≈  the same math that governs chips, choices, cities, and careers
              — applied wherever it's actually useful.
```

<br/>

## Research

<img src="./assets/research-timeline.svg" width="100%" alt="Research timeline" />

<table>
<tr>
<td width="50%" valign="top">

### TRIBE v2 — Sparse Frame Engagement Prediction
Temporal frame ablation on Meta FAIR's TRIBE architecture to find the minimum sampling density that preserves predictive signal for viewer engagement.

**Result:** 16-frame sampling holds **>0.99 Pearson r** against full-density baselines at a **7.5x** inference speedup.

`PyTorch` `Kaggle` `Video Understanding`

</td>
<td width="50%" valign="top">

### Ro-SVD — Position-Aware KV Cache Compression
Compression scheme for grouped-query attention KV caches that preserves positional structure under low-rank projection, aimed at long-context inference cost.

`Attention Mechanisms` `Inference Efficiency`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Sentinel — Cross-Modal LLM Red-Teaming
Multi-agent harness (LangGraph + OpenRouter/NVIDIA NIM) probing LLMs across five attack categories, with a cross-modal extension measuring how jailbreak success shifts across text, image, and video delivery — the "modality gap."

`LangGraph` `AI Safety` `Multi-Agent`

</td>
<td width="50%" valign="top">

### Future Work
Extending Sentinel's modality-gap measurements into a reproducible benchmark; exploring adaptive-rank variants of Ro-SVD under real serving loads.

`Open`

</td>
</tr>
</table>

<br/>

## Featured Projects

<table>
<tr>
<td width="33%" valign="top">

**Zenso**
Neural engagement analytics platform. E(t) engagement scoring with hemodynamic lag correction, six-module LangGraph agent architecture, built on TRIBE v2.

`Python` `PyTorch` `LangGraph` `FastAPI`
<br/>Status: **Active — building**

</td>
<td width="33%" valign="top">

**Sentinel**
Multi-agent red-teaming harness for LLM safety evaluation across five attack categories, with cross-modal jailbreak measurement.

`LangGraph` `OpenRouter` `NVIDIA NIM`
<br/>Status: **Active — hackathon build**

</td>
<td width="33%" valign="top">

**CivicFlow**
Automated form discovery and filling agent using LangGraph, Playwright, and Claude Vision, with an RL feedback loop for adaptive form handling.

`LangGraph` `Playwright` `Claude Vision`
<br/>Status: **Complete**

</td>
</tr>
<tr>
<td width="33%" valign="top">

**AI Chess**
Combines Stockfish's search with a multimodal LLM layer for natural-language explanation of engine decisions.

`Stockfish` `Multimodal LLM`
<br/>Status: **Active**

</td>
<td width="33%" valign="top">

**The Scar Map**
Disaster damage assessment for Indian farmers using satellite imagery, ResNet-18, and Grad-CAM explainability.

`PyTorch` `ResNet-18` `Grad-CAM`
<br/>Status: **Complete**

</td>
<td width="33%" valign="top">

**SkillFlow AI**
Peer skill-bartering platform, deployed with the JPMC Agastya Foundation.

`FastAPI` `Full-Stack`
<br/>Status: **Deployed**

</td>
</tr>
</table>

<br/>

## Tech Stack

<div align="center">

**Languages**
<br/>
<img src="https://skillicons.dev/icons?i=python,cpp,java,c" />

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
