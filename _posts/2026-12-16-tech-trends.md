---
layout: post
title: "AI-Tech-Daily - 2026-12-16"
---

# AI & Tech Daily — Wednesday, 16 Dec 2026

**Today in three lines** — OpenAI's Skydive lets ChatGPT watch a live video feed of your Mac and operate apps at 17 times its previous computer-use speed. Nvidia told Chinese customers it is halting shipments of the four chips it built to comply with US export rules. Anthropic reports 43,000 agents running on its main internal platform, writing over 90% of its merged code.

## 1. Skydive lets ChatGPT watch and drive your Mac

OpenAI launched Skydive, which streams live video of a Mac desktop to GPT-6.1 Terra so ChatGPT can click through apps, edit files and work in the browser while you watch. OpenAI says it runs at 17 times the speed of its previous computer use, and it launches for Pro and Business Premium subscribers on macOS, steered by voice or typed instructions. Why it matters: Anthropic, Google, Microsoft and Perplexity all ship computer use, but speed turns a demo into something people leave running, and an assistant watching your screen sees everything on it. Takeaway: scope which windows and apps it can see before enabling.

🔗 [OpenAI](https://openai.com/index/meet-skydive)

## 2. Nvidia stops shipping its China-compliant chips

Nvidia told Chinese customers it is halting shipments of the L20, RTX Pro 5000, RTX Pro 5500 and RTX Pro 6000D, four chips designed to comply with US export rules. The move came as Nvidia closed at $123.62 on Monday, lowest since May 2025, and as it offers Amazon up to a year to pay for AI chips. Hygon also launched a new AI chip and supernode design to replace Nvidia domestically. Why it matters: Nvidia is ceding its compliant China lineup to domestic rivals while stretching payments at home, a sign of demand it has to work for. Takeaway: check GPU supply plans for both compliance and sanctions risk.

🔗 [Techmeme](https://www.techmeme.com/261215/p5#a261215p5)

## 3. Cloudflare signs an $8.6B CPU-heavy AI deal

Cloudflare signed a seven-year agreement worth $8.6 billion or more with an unnamed US AI company, its first deal dedicating infrastructure to a single customer. Cloudflare did not name the buyer. About $7.9 billion of that is specifically for CPUs rather than GPUs. Why it matters: agents spend much of their time in sandboxes, tool calls and code execution that run on CPU, so the AI buildout is no longer only a GPU story, and edge providers are becoming contracted data centre suppliers. Takeaway: model CPU capacity in your agent cost estimates, not just model inference.

🔗 [Cloudflare](https://www.cloudflare.com/press/press-releases/2026/cloudflare-announces-86-billion-agreement-with-leading-ai-company)

## 4. An unpatched iOS sandbox escape goes public

A researcher published hotd0g, an unpatched iOS sandbox escape said to affect iOS 15.0 through the 27.3 release candidate and give an app read and write access to other apps' containers, media and library data, though not the Keychain. The author says they reported it to Apple on 24 July with no progress in five months, and that at least two other parties already had it. The claims are not independently verified. Why it matters: an unfixed escape spanning a dozen iOS versions is now public. Takeaway: treat high-value data on iOS as exposed until Apple ships a fix.

🔗 [GitHub](https://github.com/lostfnm/hotd0g)

## 5. Google pays the New York Times for training and excerpts

The New York Times signed a multiyear AI deal allowing Google to train on its text and show real-time summaries and excerpts, expanding an existing partnership. Terms were not disclosed. The arrangement covers both model training and live surfaces where Google's search and assistant products answer questions. Why it matters: it bundles training rights with live excerpts, the two things AI search needs from news, and puts a public price on content that publishers have been suing over. Takeaway: if you depend on news content, expect licensing to become a line item, not a free crawl.

🔗 [Techmeme](https://www.techmeme.com/261215/p29#a261215p29)

## 6. Anthropic counts its agents: 43,000 against 5,300 staff

Anthropic published data on running agents internally: about 43,000 ran at once on its main platform in October, roughly eight per employee and up from 30,000 in August; 72% worked in teams of 10 or more, against 1% in March; and agents write over 90% of its merged code. A 100-agent team reached 95% of its final score about ten times faster than a 10-agent team, for 1.14 times the tokens, while one team filed 61,435 permission requests in a day. Why it matters: the bottleneck moves from doing work to reviewing it. Takeaway: budget review capacity with agent capacity.

🔗 [Anthropic](https://www.anthropic.com/institute/scaling-agents)

## Also worth a look

- Microsoft Research shows an agent can strip a model's refusals by changing under 1% of its weights — [AlphaSignal](https://alphasignal.ai/news/microsoft-s-sparbliterate-strips-ai-safety-guardrails-by-changing-under-1-of).
- The Go team published contribution rules for the LLM era, covering disclosure and review of AI-assisted code — [Go Blog](https://go.dev/blog/llm-era).
- Wikimedia says component shortages tripled its hardware costs to about $13 million a year, as AI scrapers strain servers — [The Verge](https://www.theverge.com/ai-artificial-intelligence/1056516/wikimedia-wikipedia-hardware-costs-ai-bots).

## Sources scanned

Techmeme, Hacker News, OpenAI, Anthropic, Cloudflare, The Verge, Ars Technica, GitHub, Go Blog, The Register, Microsoft Research, Reuters.
