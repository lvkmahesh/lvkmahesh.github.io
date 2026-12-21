---
layout: post
title: "AI-Tech-Daily - 2026-12-08"
---

# AI & Tech Daily — Tuesday, 08 Dec 2026

**Today in three lines** — OpenAI's claimed disproof of the smooth 4D Poincaré conjecture goes out for checking, with a Lean proof covering one of its two routes. Nvidia, Microsoft, OpenAI and Notion launch an "Interoperable Context" group for sharing data between agents, without Anthropic or Google. The NSA's request that OpenAI and Anthropic pause AI cryptography work edges toward formal restrictions.

## 1. OpenAI says it has disproved the smooth 4D Poincaré conjecture

On 4 December OpenAI announced that its models had constructed infinitely many four-dimensional spaces that are topologically spheres but not smoothly so, apparently killing one of topology's oldest open problems. Nature reported the result on 5 December; the preprint is unpeer-reviewed and offers two arguments, one via Khovanov homology, one via monopoles. A Lean formalisation of the monopole route already exists, the other does not. Why it matters: AI is now producing mathematics at the edge of what humans can check, so trust rests on verification rather than announcement. Takeaway: follow the Lean repository, not the headlines.

🔗 [Nature](https://www.nature.com/articles/d41586-026-03994-0)

## 2. Rivals form an "Interoperable Context" group for agents

Nvidia, Microsoft, OpenAI and Notion published an open letter on 7 December committing to extend existing standards so different agents can share memory, documents and skills. The group, called Interoperable Context, invites other companies to join but ships no protocol draft, reference implementation or timeline, and neither Anthropic nor Google is listed as a member, leaving their MCP and Agent2Agent specs as the likely foundations. Why it matters: agents from competing vendors cannot hand work to each other without shared plumbing, and whoever defines it shapes the next platform layer. Takeaway: keep your agent's context exportable and standards-based.

🔗 [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-07/nvidia-openai-microsoft-unite-to-make-ai-agents-more-useful)

## 3. The NSA's crypto-research pause starts to harden into rules

The NSA asked OpenAI and Anthropic to pause or tightly compartmentalise research in which AI models attack cryptographic problems, per New York Times and Financial Times reports that neither agency nor labs confirmed. Reuters reported on 6 December that the agency is weighing formal restrictions; Bloomberg says officials want discoveries affecting cryptography routed through government first. The trigger was internal findings suggesting some encryption could weaken sooner than expected. Why it matters: the first real brake on frontier AI research is coming from an intelligence agency, quietly. Takeaway: expect review gates and delayed publication for AI-assisted cryptanalysis.

🔗 [Reuters](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/)

## 4. HashiCorp's own CI bots pushed secret-stealing code

On 5 December two legitimate HashiCorp automation accounts pushed malicious code into twelve hashicorp repositories in about six hours. No pull request was merged: the bots had write access, so a pushed branch was enough to run attacker workflows with repository secrets. Run logs show credentials leaving vault, terraform-provider-azurerm, go-discover and enos, and release and signing secrets packed into artifacts in terraform-provider-google. Aikido separately reported stolen release keys. Why it matters: branch protection is useless when the insider is the bot. Takeaway: scope CI tokens per repo and environment, rotate signing keys, audit what automation can push.

🔗 [SafeDep](https://safedep.io/blog/hashicorp-ci-bot-secret-theft)

## 5. GitHub's Copilot Fusion tops the coding-agent index on cost

GitHub made Copilot Fusion generally available on 7 December. Rather than picking one model per prompt, it chooses a plan each turn — single model, cascade with a judge, or draft-and-critique — and sends routine steps to cheaper models. On the Artificial Analysis Coding Agent Index it ranks first with a score of 60 at $4.13 per task, versus $12.61 for Claude Code with Opus 5.5, and leads Terminal-Bench 4.1 at 71.2%. Why it matters: the coding-agent race is moving from raw model quality to orchestration and token efficiency. Takeaway: compare cost per completed task, not benchmark scores.

🔗 [GitHub Blog](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)

## 6. Meta brings its Muse agent to the European Union

Meta launched Muse, its personal AI agent, in the EU on 7 December for adults on iOS, Android, muse.ai and WhatsApp. Muse connects to Instagram, email, calendars and shopping or travel sites, and can chain steps such as turning a saved recipe into a shopping list or chasing a refund; sending mail or buying needs user approval. It is free for light use, with paid tiers above that. Why it matters: a consumer agent distributed at WhatsApp scale will teach more people what delegation feels like than any developer tool. Takeaway: permission scope and undo matter more than model quality.

🔗 [Meta Newsroom](https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/)

## Also worth a look

- Meta contributed Velox, its open-source query execution engine, to the Linux Foundation, which will form a vendor-neutral Velox Foundation — [Linux Foundation](https://www.linuxfoundation.org/press/linux-foundation-announces-intent-to-launch-velox-foundation).
- Google doubled API prices for its Gemini coding models as introductory pricing ends — [The Register](https://www.theregister.com/ai-and-ml/2026/12/07/google-doubles-api-prices-for-gemini-coding-models/5315004).
- Dario Amodei said the US should not pause AI development unless a verifiable global pause includes China — [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-07/anthropic-ceo-says-us-shouldn-t-pause-ai-unless-china-joins).

## Sources scanned

Techmeme, Hacker News, Bloomberg, Reuters, Nature, The Register, The Verge, GitHub Blog, Meta Newsroom, SafeDep, Linux Foundation, Google AI Studio release notes, The Hindu, heise online.
