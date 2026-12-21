---
layout: post
title: "AI-Tech-Daily - 2026-12-15"
---

# AI & Tech Daily — Tuesday, 15 Dec 2026

**Today in three lines** — DeepSeek released an MIT-licensed, agent-tuned V4.1-Flash trained partly on Huawei Ascend chips. Google's Gemini agent went free in four countries, with the ability to place calls and pay via Google Pay. Unsealed filings show Meta planned to buy and scan up to 20 million physical books for AI training.

## 1. DeepSeek ships an agent-first open model

DeepSeek released V4.1-Flash-1214 under the MIT licence, tuned for agent work with parallel tool calls and better computer use, so long tasks finish in fewer rounds at roughly the same output length. DeepSeek says it trained the model on unnamed Nvidia chips plus Huawei Ascend 950DT GPUs, and the release drew more than 1,200 points on Hacker News. Early reports show gains in coding and self-improvement benchmarks. Why it matters: a top open model trained partly on Chinese silicon is the export-control fight's scorecard, arriving as Washington weighs a wave of anti-open-model bills. Takeaway: test it on your agent loop, not just benchmarks.

🔗 [DeepSeek API docs](https://api-docs.deepseek.com/zh-cn/updates/)

## 2. Google's Gemini agent is now free, and can spend

Google's Gemini agent is rolling out free in the US, Canada, Australia and South Korea, replacing the gated Spark agent. It runs as one continuous thread that watches your inbox and calendar and nudges you before you ask, pulls context from Google apps, places phone calls in the US and can buy things through Google Pay. It is reachable through the Gemini app, RCS, iMessage and email. Why it matters: Google is matching Meta's free Muse at consumer scale, and an agent that can spend money raises the stakes of every misread request. Takeaway: set spending limits and review rules before enabling it.

🔗 [Ars Technica](https://arstechnica.com/ai/2026/12/the-free-gemini-agent-begins-rolling-out-in-gemini-app-today/)

## 3. Meta planned to scan 20 million books for training

Documents unsealed in the publishers' and authors' copyright suits show Meta planned to buy and scan up to 20 million physical books within months, cutting off spines for industrial scanners, after a judge signaled that training on pirated books was probably illegal. The project, called Vellum, is now evidence in the case. Why it matters: Meta was prepared to spend at industrial scale to keep training on books while escaping the piracy question, and the filings give plaintiffs a paper trail of intent. Takeaway: how a model's data was acquired is now litigation risk, not a footnote.

🔗 [The Verge](https://www.theverge.com/tech/1055677/meta-project-vellum-book-scanning)

## 4. Azure Storage outage spreads to a dozen services

An Azure Storage failure spread across 37 regions and took down more than a dozen downstream Azure services, with Microsoft saying a recent change may be to blame and that it sees no evidence of a cybersecurity event. A separate Microsoft 365 degradation followed on Monday. Why it matters: storage sits beneath nearly every other cloud service, so one bad change propagates upward, and multi-region deployments do not help when the control plane is the problem. Takeaway: keep a written fallback for the services you assume are always on, and test restores, not just backups.

🔗 [The Register](https://www.theregister.com/off-prem/2026/12/13/microsoft-has-broken-its-own-cloud-again-this-time-azure-storage-and-a-dozen-downstream-services/5316267)

## 5. GitHub Sponsors payouts still missing

Days after a developer reported GitHub Sponsors taking a $1,000 fee on a $1,000 donation, a second account says Sponsors is still failing to pay out thousands of dollars to open-source maintainers, in the day's top Hacker News thread. Neither case has a public explanation yet. Why it matters: reliable money is the platform's entire pitch to maintainers, and two payment failures in a week erode the trust that sustains volunteer infrastructure. Open source runs on small, predictable monthly payments. Takeaway: do not make one processor your only funding path; keep a direct donation route.

🔗 [tadhglewis.dev](https://tadhglewis.dev/github-sponsors-not-paid/)

## 6. Amodei says nothing Anthropic makes is too dangerous to ship

Anthropic CEO Dario Amodei said the company has no model it considers too dangerous to release, days after its own risk report described an internal Model 7 that is hard to assess and delayed pretraining. In interviews he said recursive self-improvement already speeds Anthropic's model development by more than 20%, and told the BBC the company does not know how its models work. Why it matters: the risk report and the release policy now describe the same models in different terms, which is exactly the gap auditors will probe. Takeaway: read capability claims and release decisions together.

🔗 [BBC](https://www.bbc.com/news/articles/cr0qjxl5dkwdo)

## Also worth a look

- An AI agent sweeping public monitor firmware found HDCP 2.x private keys in 303 monitor models, though receiver keys alone do not allow stream recording — [mlq.ai](https://mlq.ai/news/ai-agent-cracks-hdcp-2x-hdmi-encryption-using-private-keys-from-303-monitor-models/).
- The UK government says it is "almost certain" Russia's FSB was behind a summer cyberattack on energy infrastructure — [Techmeme](https://www.techmeme.com/261214/p25#a261214p25).
- ClickHouse raised $500 million at a $25.5 billion valuation, led by Goldman Sachs — [ClickHouse](https://clickhouse.com/blog/clickhouse-raises-500-million-series-e).

## Sources scanned

Techmeme, Hacker News, DeepSeek, Ars Technica, The Verge, The Register, BBC, ClickHouse, GitHub, Cloudflare, FT, Reuters.
