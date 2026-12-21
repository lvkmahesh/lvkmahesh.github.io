---
layout: post
title: "AI-Tech-Daily - 2026-12-12"
---

# AI & Tech Daily — Saturday, 12 Dec 2026

**Today in three lines** — Anthropic raised its own misalignment risk rating and pushed pretraining of its next frontier model to January. GitHub's final account of its May breach says one poisoned VS Code extension led to roughly 4,300 internal repositories being copied. Nvidia told Congress it will keep ownership of systems sold to regional clouds so it can track where every chip ends up.

## 1. Anthropic marks its own risk register down, and slows down

Anthropic updated its August Risk Report: catastrophic misalignment risk moves from "very low" to "low" and automated AI R&D risk from "low" to "uncertain", not after an incident but because its newest model is harder to assess. The dominant driver is security: no frontier lab, Anthropic included, can apparently stop the best-resourced attackers stealing weights. It is delaying pretraining of its next frontier model until January, testing a 14-day wait before new models do capabilities research, and training top models on locked-down clusters. Why it matters: a lab is publicly conceding its safeguards lag its models. Takeaway: watch the schedule, not the rating.

🔗 [Anthropic](https://www.anthropic.com/news/risk-report-updates)

## 2. GitHub counts the damage from one VS Code extension

GitHub published its final account of the May breach. A malicious auto-update of the Nx Console VS Code extension stole an employee's command-line token on 18 May; within minutes the attacker pushed workflows that printed secrets in eleven internal repositories, then copied roughly 4,300 internal repos, up from the 3,800 first reported. A third-party review found some repos held limited customer data, and affected enterprise customers were notified on 10 December. Why it matters: one auto-updating extension on one laptop reached the platform most code lives on. Takeaway: if you ever installed that Nx Console version, rotate credentials now.

🔗 [GitHub Blog](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)

## 3. Claude Duet leaves preview with standing rules

Claude Duet, Anthropic's proactive work agent, left research preview with no waitlist in more than 150 countries for Pro, Max, Ultra and Team subscribers, with the EEA, UK and Switzerland to follow. It runs on Opus 5.5 by default, asks for check-ins about a third less often, accepts standing rules such as posting Slack updates without asking, and still asks before payments or deletions. Stripe now plugs in so it can set up and run a business. Why it matters: autonomy is shifting from per-step approval to user-written rules. Takeaway: write those rules as carefully as permissions.

🔗 [Claude](https://claude.com/resources/articles/claude-duet-waitlist-lifted)

## 4. Nvidia offers to keep owning the chips it sells

In prepared remarks for a closed-door House intelligence committee hearing, Jensen Huang said Nvidia will retain ownership of the systems it supplies to regional cloud providers, giving it visibility into where every system is and who is using it. He argued the model would have prevented the Megaspeed diversion, because a cloud provider cannot resell hardware it does not own. Why it matters: Nvidia is trading clean sales for auditable tracking, effectively becoming a landlord for its own chips. Takeaway: expect lease-style compute deals and tighter end-user reporting, as tracking becomes a real sales feature.

🔗 [The Verge](https://www.theverge.com/tech/1054033/jensen-huang-nvidia-house-intelligence-hearing)

## 5. Encryption scanning rides the defense authorization bill

The House folded the entire STOP CSAM Act into the FY2027 defense authorization bill. The bill creates liability for services that fail to detect child abuse material, and cryptographer Matthew Green argues that in practice it will push cloud providers to scan encrypted files, weakening end-to-end encryption for everyone. A separate bid to attach FISA Section 702 reauthorization failed, though House Rules may revisit it. Why it matters: encryption and surveillance policy is now decided inside must-pass spending bills with little debate and almost no recorded votes. Takeaway: track the NDAA text, not the press releases.

🔗 [Cryptography Engineering](https://blog.cryptographyengineering.com/2026/12/11/stop-the-stop-csam-act/)

## 6. Google puts TensorFlow into maintenance mode

Google moved TensorFlow into maintenance mode with version 2.22 and now recommends Keras 3, JAX or TorchTPU, which runs PyTorch on TPUs, for new generative AI work. The framework that defined production machine learning for a decade will keep receiving fixes but no new features. Why it matters: Google is pointing its own accelerators at PyTorch, effectively conceding the framework war to Meta's ecosystem and simplifying what new projects should target, though existing models keep running. Takeaway: start new training work on JAX or PyTorch, and budget migration time for TensorFlow pipelines you still depend on.

🔗 [Techmeme](https://www.techmeme.com/261211/p13#a261211p13)

## Also worth a look

- Border control systems in six countries exposed millions of travellers' passport records, including those of world leaders, before being fixed — [Ars Technica](https://arstechnica.com/security/2026/12/the-passport-data-of-world-leaders-was-exposed-by-flaws-in-border-systems/).
- Alibaba's Qwen-SVG renders text, images, animation and audio as one executable code file, making multimodal output editable source — [arXiv](https://arxiv.org/abs/2612.15631).
- Meta and Nvidia report a 4x training speedup on Vera Rubin NVL72 racks using PyTorch's TorchTitan — [PyTorch](https://pytorch.org/blog/meta-and-nvidia-accelerate-a-muse-spark-open-pretraining-workload-4x-on-vera-rubin-nvl72-with-torchtitan).

## Sources scanned

Techmeme, Hacker News, Anthropic, Claude, GitHub Blog, The Verge, TechCrunch, Ars Technica, Cryptography Engineering, PyTorch Blog, Reuters, Axios.
