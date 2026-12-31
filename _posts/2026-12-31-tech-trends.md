---
layout: post
title: "AI-Tech-Daily - 2026-12-31"
---

# AI & Tech Daily — Thursday, 31 Dec 2026

**Today in three lines** — A hacker defaced France's National Assembly website and claims to have taken millions of land registry records. Two Linux flaws surfaced: ConfusedTCP can crash servers remotely, and a glibc bug lets any local user become root. Google expects its TPU output to match Nvidia's AI chip volumes in 2027.

## 1. France's parliament defaced as a land registry breach surfaces

Overnight a hacker calling themselves 0xRuby defaced the French National Assembly's website with a black page and hit the legislative elections site. The same name claims roughly 81 million records from the land registry, whose breach around 23 December is confirmed though its size is not; the hacker told franceinfo the motive was money and fun. Prime Minister Sébastien Lecornu promised to speed up securing state systems, calling the wave of attacks unprecedented. Why it matters: France shut its traffic fines payment site days ago, and citizen registries are the raw material for fraud. Takeaway: assume public records are a target and watch for identity-theft attempts.

🔗 [Euronews](https://www.euronews.com/2026/12/30/french-national-assembly-and-legislative-election-websites-hit-by-overnight-cyberattack)

## 2. Two Linux holes: one remote, one a local root

Two Linux holes surfaced at once. ConfusedTCP lets a forged network error message corrupt the kernel remotely with no login on machines using IPv4 and IPv6; it dates to 2012 and can be slow, one test server falling after 48 minutes. A separate 26-year-old glibc bug lets any logged-in user become root without a password on Debian, Ubuntu, Red Hat and Fedora; fixes began on 8 December and details are now public. Why it matters: millions of servers and container images carry both, and some older kernel lines remained unpatched today. Takeaway: patch hosts and rebuild containers, not just one or the other.

🔗 [oss-security](https://www.openwall.com/lists/oss-security/2026/12/29/9)

## 3. Claude Opus 5.6 keeps API data for 30 days by default

Claude Opus 5.6 now keeps what business customers send through its API for 30 days for safety checks, including customers who had been promised zero data retention; firms that need nothing stored must qualify for an exemption. The rule dates from 21 December, and The Information reports a backlash from some companies. Why it matters: a company that promised its own clients nothing is kept cannot simply switch to the newest model, and safety monitoring has become a procurement constraint. Consumer plans do not change. Takeaway: re-read data-processing terms before upgrading to a new model tier.

🔗 [Claude changelog](https://claude.com/changelog/claude-opus-5-6-data-retention)

## 4. Oracle borrows to buy OpenAI's Broadcom-designed chips

Oracle is borrowing up to $15.7 billion in a loan reportedly backstopped by Broadcom to buy OpenAI's Jalapeño chips, which Broadcom helped develop, The Information and CNBC report. An earlier report named Nvidia as the likely lender. Why it matters: if the report holds, the supplier is lending the customer the money to buy its own chips, and Broadcom is exposed twice if AI demand falls short; the buildout is increasingly financed through the vendor chain. The companies have not confirmed the report. Takeaway: track who is lending to whom, not just who is buying.

🔗 [CNBC](https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html)

## 5. Google's TPU volumes to match Nvidia's in 2027

Google expects contract chipmakers such as TSMC to make about as many of its TPUs as Nvidia's AI GPUs in 2027, two sources told Reuters. Google designs the TPUs for its own data centres and rents them through its cloud. But equal counts are not equal compute: Nvidia lists its Rubin chip at nearly three times Google's peak training speed. Why it matters: Nvidia's biggest customers would gain a second supplier at real scale, and Google's TPUs become leverage in compute pricing even without matching performance. Takeaway: compare total cost per completed training job, not chip counts.

🔗 [TrendForce](https://www.trendforce.com/news/2026/12/30/news-google-closes-in-on-nvidia-with-2027-tpu-production-reportedly-to-match-the-chip-giants-ai-gpu-volumes)

## 6. General AI models steered a real car, no driving training

Researchers at startup Axiom Math put general AI models in control of a real car. One from Google and one from OpenAI scored perfectly on closed courses without any training for driving, though the cars moved slowly and often stopped while the model was thinking. Nothing was tested on public roads. Why it matters: it shows skills carrying over to a task nobody trained them for, a hint that general models can pick up control problems cheaply, but it is far from a self-driving system. Takeaway: do not confuse benchmark skill transfer with road readiness.

🔗 [Yahoo Tech](https://tech.yahoo.com/ai/gemini/articles/ai-models-teaching-themselves-drive-102005671.html)

## Also worth a look

- Meta's AI chief Alexandr Wang was recorded calling humans "so stupid" and using a slur at a private event; he called the language "totally dumb and wrong" — [The Verge](https://www.theverge.com/ai-artificial-intelligence/1063402/meta-ai-alexandr-wang-recording).
- Analysts expect Amazon, Alphabet, Meta, Microsoft and Oracle to spend $1.2 trillion on buildings and equipment in 2027, more than the rest of the S&P 500 combined — [FT via StockAnalysis](https://stockanalysis.com/news/big-tech-capex-2027-outspend-sp-500/).
- An AI system performed three kinds of spine procedure on donated human tissue, succeeding in 91% of 23 attempts, without a surgeon steering — [arXiv](https://arxiv.org/abs/2612.46970).

## Sources scanned

Techmeme, Hacker News, Euronews, oss-security, Claude changelog, CNBC, TrendForce, Yahoo Tech, The Verge, arXiv, FT.
