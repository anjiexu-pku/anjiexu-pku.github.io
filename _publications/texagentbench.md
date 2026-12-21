---
title: "From Local Edits to Repository Closure: A Benchmark and Evolved Skills for LaTeX Authoring Agents"
collection: publications
category: conferences
permalink: /publication/texagentbench/
date: 2026-12-21
venue: AAAI 2027
accepted: true
arxivurl: https://arxiv.org/abs/2612.28517
codeurl: https://github.com/xrh917/Texagent-aaai
workflow: /images/publications/texagent-workflow.png
byline: "Ruohan Xu, **Anjie Xu**, Leye Wang"
excerpt: "TexAgentBench tests whether agents can keep LaTeX sources, compiled PDFs, and submission files consistent across 750 tasks. With TexAgent-Skills, agents check their edits against the rendered paper and fix remaining errors before submission."
---

[arXiv]({{ page.arxivurl }}) | [Code]({{ page.codeurl }})

A paper can compile successfully and still contain an unresolved citation, an outdated conference footer, or a link that reveals the authors’ identities in a double-blind submission.

{% include texagent-workflow.html paper=page %}

**TexAgentBench** evaluates how well agents handle these dependencies across 750 tasks in six categories. Each task asks whether the repository builds, whether the source and rendered paper agree, and whether the submission package meets the requested constraints.

We developed **TexAgent-Skills** by studying recurring failures and turning them into reusable editing and verification steps. Across three agent–model configurations, the average Completion score on TexAgentBench rose from 0.614 without skills to 0.856 with TexAgent-Skills.
