---
layout: post
title: "AI-Tech-Daily - 2026-12-14"
---

# AI & Tech Daily — Monday, 14 Dec 2026

**Today in three lines** — OpenAI published 12 preprints claiming proofs of abc, Schanuel and the extended Riemann hypothesis, with only parts machine-checked. Seagate has sold out its entire 2027 hard-drive output, and PC prices are rising at more than twice inflation. India will require new WhatsApp accounts to be tied to a SIM card from 1 January.

## 1. OpenAI posts proofs for three famous problems, unchecked

OpenAI added 12 preprints dated 11 December to its public mathematics repository, claiming proofs of the abc conjecture, Schanuel's conjecture and the extended Riemann hypothesis. A page on MIT's maths site reports that the Lean formalisation of the Riemann claim passes checking, but the manuscripts are treated as raw research data, not accepted proofs, and no specialist has reviewed them. It lands five days after Anthropic mathematician Levent Alpöge claimed an abc proof made with Claude. Why it matters: two labs now race on the same famous problems, and machine checking, not the press cycle, is the fast referee. Takeaway: read the Lean, not the abstract.

🔗 [OpenAI math repository](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf)

## 2. Seagate sells out 2027 while PC prices climb

Seagate says its entire 2027 hard drive production is already sold, gross margins have climbed from 20% to 60%, and it keeps raising prices without finding a ceiling. An FT analysis finds US PC prices up 10.5% in the year to November and eurozone prices up more than 13%, over more than twice overall inflation. Why it matters: bulk storage has joined GPUs and memory as a sold-out input, and the AI buildout's bill is now reaching ordinary buyers of laptops and desktops. Takeaway: if you refresh hardware on a calendar, buy earlier or extend lifetimes.

🔗 [Tom's Hardware](https://www.tomshardware.com/pc-components/hdds/seagate-has-sold-out-all-of-next-years-hdd-supply-keeps-raising-prices-to-test-demand-and-still-hasnt-hit-a-price-ceiling-margins-surge-from-20-percent-to-60-percent-amid-14-quarter-shortage)

## 3. India ties new WhatsApp accounts to a SIM card

India will require new WhatsApp and similar messaging accounts to be registered against a phone's SIM card from 1 January, with tighter rules for existing users to follow, days after officials dropped a plan that would have cut apps off when a SIM was removed. Regulators say it improves traceability; critics say it ties every chat identity to a government-registered number and burdens multi-SIM and Wi-Fi-only users. Why it matters: India is WhatsApp's largest market, so the rule sets a template other governments can copy. Takeaway: if you build on messaging APIs there, plan onboarding around SIM verification.

🔗 [Techmeme](https://www.techmeme.com/261213/p1#a261213p1)

## 4. Home Assistant forces a patch by cutting remote access

Home Assistant shipped 2026.12.2 as a critical security update, replacing orjson, the JSON library whose severe flaws were published after months without a maintainer response, with a hardened fork. Nabu Casa, the project's commercial arm, disabled cloud remote access for any installation on 2026.12.1 or older until it updates. Why it matters: an open-source hub sitting on millions of home networks forced an upgrade by switching off a feature many users rely on, a model for how volunteer projects handle critical dependencies. Takeaway: patch now, and audit what your smart home exposes to the internet.

🔗 [Home Assistant](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/)

## 5. Video games derail AI agents mid-attack

Security firm Tracebit found that leaving video games in the path of AI agents attacking a deliberately vulnerable AWS environment derailed them; BleepingComputer puts the effect at 21% fewer attack objectives reached across seven frontier models. The trick exploits an agent's tendency to pursue interesting side quests. Why it matters: as labs rate their own models dangerous at hacking, cheap behavioural tricks like this may matter as much as patching, and defenders are experimenting with the same autonomy attackers use. Takeaway: if you run agents with network access, constrain goals and log every tool call.

🔗 [The Verge](https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games)

## 6. Memory safety bolted onto C at compile time

Safe C and Safe C++ add memory-safety checks to existing C and C++ code at compile time, rather than requiring a full rewrite in Rust. The project drew attention on Hacker News for targeting the enormous body of legacy code that will never be ported. Why it matters: most critical infrastructure still runs on C, and memory bugs remain the backbone of exploitable vulnerabilities, so incremental checking reaches codebases a rewrite never will. Takeaway: pilot the compiler on one legacy service, measure its false-positive rate, and start with the code that parses untrusted network input.

🔗 [Safe C Project](https://safe-c-project.github.io/)

## Also worth a look

- Anthropic ran AI-led interviews with 490,074 Claude users; safer AI topped the global wish list, but access ranked first in lower-income countries — [Techmeme](https://www.techmeme.com/261212/p21#a261212p21).
- An oss-security post details MediaTek router driver flaws covering WPA2/WPA3 authentication bypass and SAE key recovery — [oss-security](https://www.openwall.com/lists/oss-security/2026/12/12/5).
- Character.AI's bankruptcy filings suggest it collected data on 190 million users, with 100 million-plus possibly under 18 — [Techmeme](https://www.techmeme.com/261212/p17#a261212p17).

## Sources scanned

Techmeme, Hacker News, OpenAI, Tom's Hardware, Home Assistant, The Verge, BleepingComputer, oss-security, FT, Reuters, MIT, Safe C Project.
