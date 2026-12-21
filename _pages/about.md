---
permalink: /
title: "Anjie Xu / 许安杰"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

About Me
========

I am a Ph.D. student supervised by Prof. [Leye Wang](https://wangleye.github.io/) at the School of Computer Science, Peking University.
Prior to this, I completed my bachelor's degree through the Kang Jichang Honors Program in Computer Science at Northwestern Polytechnical University.

My research interests include **Academic Data Management**, **Data Privacy Protection**, and related fields. I am passionate about exploring innovative solutions to challenges in Computer Science, Mathematics, and Physics.
Recently, I have also been working on **AI Agents** and **Agent Skill Evaluation**, especially on practical benchmarking systems for utility and security.

Education
=========

- 2024 - present: Ph.D. student in Computer Science, **Peking University**
- 2020 - 2024: B.S. in Computer Science (Kang Jichang Honors Program), **Northwestern Polytechnical University**

Publications
============

{% assign texagent = site.publications | where: "url", "/publication/texagentbench/" | first %}
* *{{ texagent.title }}* <br/>
{{ texagent.byline }} <br/>
<span class="publication-badge publication-badge--accepted">{{ texagent.venue }} · Accepted 🎉</span><br/>
[arXiv]({{ texagent.arxivurl }}) | [Code]({{ texagent.codeurl }}) | [Overview]({{ texagent.url | relative_url }})

{{ texagent.excerpt }}

{% include texagent-workflow.html paper=texagent %}

* *SkillBridge: Cost-Aware Diagnosis and Repair of Cross-OS Compatibility Defects in Agent Skills* <br/>
**Anjie Xu**, Zixing Wang, Yifeng Cai, Leye Wang <br/>
<span class="publication-badge publication-badge--accepted">ICSE 2027 · Accepted 🎉</span><br/>
[arXiv](https://arxiv.org/abs/2611.26256) | [Code](https://github.com/TankTechnology/SkillBridge)

SkillBridge is a cost-aware multi-agent system for diagnosing and repairing cross-operating-system compatibility defects in agent skills. The camera-ready materials and implementation are available in the public project repository.

<figure class="publication-figure">
  <a href="https://arxiv.org/abs/2611.26256" aria-label="Open the SkillBridge paper">
    <img src="https://github.com/TankTechnology/SkillBridge/raw/main/figures/skillbridge-workflow.png" alt="SkillBridge system architecture">
  </a>
  <figcaption>System overview · contract construction, static selection, validation, repair, and review</figcaption>
</figure>

* *Do Protein–Ligand Structure Models Use Ligands as Evidence for Receptor State?* <br/>
**Anjie Xu**, Fengli Xu <br/>
<span class="publication-badge publication-badge--award">ICAIS 2026 AI Paper Track · <strong>🎉 Best Paper Award</strong></span>; full paper forthcoming<br/>
[ICAIS program](https://icais.ai/2026/program/)

This work introduces Multi-State Counterfactual Conformer Matching (MS-CCM), an audit for testing whether protein–ligand structure models use ligand identity to select the corresponding receptor state. The paper received the **🎉 Best Paper Award** at ICAIS 2026; the full paper will be added when the official publication page is available.

* *SkillFab: An Agent-Native Skill Production Platform* <br/>
**Anjie Xu**, Yifeng Cai, Yi Li, Zixing Wang, Zhiyu Zhang, Jingfan Chen, Ruohan Xu, Leye Wang <br/>
**Technical Report**, 2026 <br/>
[Report](https://github.com/cybtopia/skillfab-report/blob/main/skillfab-system-design.pdf) | [skillfab.ai](https://skillfab.ai/)

<a class="homepage-preview" href="https://github.com/cybtopia/skillfab-report/blob/main/skillfab-system-design.pdf" aria-label="Open the SkillFab technical report">
  <img src="/images/publications/skillfab-abstract-preview.png" alt="SkillFab technical report first page abstract preview">
</a>

* *SkillTester: Benchmarking Utility and Security of Agent Skills* <br/>
Leye Wang, Zixing Wang, **Anjie Xu**  
**arXiv:2603.28815**, 2026  
[Paper](https://arxiv.org/abs/2603.28815) | [Code](https://github.com/skilltester-ai/skilltester) | [skilltester.ai](https://skilltester.ai)

SkillTester is an agent-driven benchmark system for evaluating agent skills from both utility and security perspectives. It compares paired baseline and with-skill executions, preserves raw task-level evidence, and generates structured reports that help users judge whether a skill is useful and safe before adoption.

<figure class="publication-figure">
  <a href="https://arxiv.org/abs/2603.28815" aria-label="Open the SkillTester paper">
    <img src="https://github.com/skilltester-ai/skilltester/raw/main/pics/skilltester.png" alt="SkillTester dashboard">
  </a>
  <figcaption>SkillTester dashboard · paired utility and security evaluation for agent skills</figcaption>
</figure>

* *ChatPD: An LLM-driven Paper-Dataset Networking System* <br/>
**Anjie Xu**, Ruiqing Ding, Leye Wang  
**CCF-A**, KDD 2025 Applied Data Science Track  
[Paper](https://arxiv.org/abs/2505.22349) | [Code](https://github.com/ChatPD-web/ChatPD) | [Deployed Website](https://chatpd-web.github.io/chatpd-web/) | [Video](https://www.bilibili.com/video/BV1jjt8zwE5f/)

<figure class="publication-figure">
  <a href="https://arxiv.org/abs/2505.22349" aria-label="Open the ChatPD paper">
    <img src="https://github.com/ChatPD-web/ChatPD/raw/main/pic/system_arch.png" alt="ChatPD system architecture">
  </a>
  <figcaption>ChatPD system architecture · paper collection, dataset extraction, and paper–dataset networking</figcaption>
</figure>

<!-- <div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin-top: 10px; margin-bottom: 20px;">
  <iframe src="//player.bilibili.com/player.html?isOutside=true&aid=114997917195022&bvid=BV1jjt8zwE5f&cid=31585208959&p=1" 
          scrolling="no" 
          frameborder="0" 
          allowfullscreen 
          allow="fullscreen; picture-in-picture"
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
  </iframe>
</div> -->

Projects
========

<div class="project-feature">
  <a class="project-feature__media" href="https://tanktechnology.github.io/CLRS-Lean/" aria-label="Open CLRS-Lean project page">
    <img src="/images/projects/clrs-lean-logo.png" alt="CLRS-Lean project mark">
  </a>
  <div class="project-feature__body">
    <h3 class="project-feature__title">CLRS-Lean</h3>
    <p class="project-feature__description">A Lean 4 formalization project for CLRS-style algorithm correctness proofs, connecting classic algorithm reasoning with machine-checkable proofs.</p>
    <p class="project-feature__links"><a class="project-feature__url" href="https://tanktechnology.github.io/CLRS-Lean/">tanktechnology.github.io/CLRS-Lean</a></p>
  </div>
</div>


Blog
======

<div class="latest-work-card">
  <p class="latest-work-card__eyebrow">Latest Systems Work · July 2026</p>
  <h3 class="latest-work-card__title">Booting Asterinas on real RISC-V hardware</h3>
  <p class="latest-work-card__summary">From U-Boot's <code>booti</code> handoff through early virtual memory, OSTD/SMP, rootfs, and PID 1 on Milk-V Megrez.</p>
  <a class="latest-work-card__link" href="{% post_url 2026-07-23-booting-asterinas-riscv-megrez %}">Read how we booted an OS <span aria-hidden="true">→</span></a>
</div>

{% for post in site.posts %}
- **{{ post.date | date: "%Y-%m-%d" }}** — [{{ post.title }}]({{ post.url }})
{% endfor %}

Awards
======

- 2026, **🎉 Best Paper Award**, ICAIS 2026 AI Paper Track, for *Do Protein–Ligand Structure Models Use Ligands as Evidence for Receptor State?* ([official program](https://icais.ai/2026/program/))
- 2024, **Outstanding Graduate Student**, Northwestern Polytechnical University (西北工业大学优秀毕业生)
- 2023, **National Special Prize (University Group)**, CCF Sinan Cup Quantum Computing Competition (CCF量子计算司南杯全国高校组特等奖)

Experience
===========

- Teaching Assistant of *AI Agent Programming Practice* by Dr. [Bojie Li](https://01.me/) (Co-Founder & Chief Scientist of Pine AI), Zhongguancun Academy ([Course Homepage](https://01.me/2025/07/ai-agent-hackathon-2025summer/)), 2025 Summer 
- Teaching Assistant of *Data Structures and Algorithms (A)* by Prof. [Leye Wang](https://wangleye.github.io/), Peking University, 2024 Fall
- Quantitative Trading Intern, MetaLight Inc., Oct 2023 – Jun 2024  
  Built and optimized quantitative trading algorithms for power trading systems

Skills
======

- **Programming Languages**: Rust, Python, C++
- I also have some experience with **Operating Systems**.


Hobbies
=======

Outside of my academic work, I enjoy reading, writing short articles to share my thoughts, and watching anime such as *K-On!* (轻音少女) and *Pretty Derby* (赛马娘).
