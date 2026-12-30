---
layout: post
title: "AI-Tech-Daily - 2026-12-30"
---

# AI & Tech Daily — Wednesday, 30 Dec 2026

**Today in three lines** — Someone broke into a Google test environment and copied code from two Gemini 4 models; whether the trained weights went too is unknown. Anthropic apologised for an undisclosed device-fingerprinting test in its Claude desktop app. The heads of Google, OpenAI, Anthropic, Meta and SpaceX will testify on AI safety on 9 February.

## 1. Gemini 4 model code stolen from a Google test environment

An intruder used a flaw involving an employee's login to get into a Google test environment on 24 and 25 December and copied code from Gemini 4 Hydrogen and Carbon. Google sees no sign that user or training data was accessed or that the models were altered, and it is working with law enforcement. Its notice to investors does not say whether the trained weights were taken. Why it matters: code alone does not run a model, but test systems are targets too, and Google now arrives at a February hearing with something fresh to explain. Takeaway: isolate test environments from employee credentials.

🔗 [Google](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)

## 2. Anthropic apologises for a hidden device check

Anthropic apologised for a hidden device-fingerprinting check in the Claude desktop app, calling the code broader than it needed to be. It ran on under 10% of personal accounts between 15 and 27 December, read no chats or documents, and is being removed; the phone apps had a similar test. Axios counts it as the second undisclosed tracker Anthropic has pulled this year, after one meant to spot users in China. Why it matters: users learned about the check from outside researchers, not the company, which is a trust problem for a lab that sells safety. Takeaway: install the app update and check what it reports home.

🔗 [Claude Help Center](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)

## 3. Five AI chiefs to face Congress on 9 February

Dario Amodei, Sundar Pichai, Mark Zuckerberg, Sam Altman and Elon Musk have agreed to testify on AI safety on 9 February before the House Energy and Commerce Committee. Its incoming Democratic chair, Frank Pallone, says Congress has a responsibility to set rules for AI. It will be the new House's first big AI hearing, and Google will arrive days after disclosing the Gemini code theft. Why it matters: five rival chiefs at one table make safety commitments comparable, though a hearing makes no law by itself. Takeaway: watch what each promises about testing and release, not the soundbites.

🔗 [Axios](https://www.axios.com/2026/12/29/ai-anthropic-amodei-altman-musk-meta-hearing)

## 4. An anonymous claim to have proved the Langlands program

An anonymous GitHub account posted what it says are computer-checkable proofs of a large part of the Langlands program, often called maths' grand unified theory, and of the grand Riemann hypothesis. An AI-assisted audit led by MIT's Andrew Sutherland had found no errors as of the morning, but it is not finished. A proof checker confirms a proof matches the statement in the file; people still have to confirm the statement says what it should. Why it matters: anyone can now post a monumental claim, and verification is the bottleneck. Takeaway: read what was proved, not just that it compiled.

🔗 [Scientific American](https://www.scientificamerican.com/article/was-maths-grand-unified-theory-just-solved-by-ai/)

## 5. Ansible Galaxy breach exposes GitHub tokens

Attackers ran code inside Ansible Galaxy, the official library for shared Ansible collections, from 7 December and hunted for users' GitHub tokens. Lava Security's report says 62 tokens showed up in public logs; whether any were used is not established. Those tokens could let someone read or modify private repositories. Red Hat is investigating and Galaxy remains offline. Why it matters: Ansible automates server setup, so its library sits inside many production pipelines, and one compromised login can spread widely. Takeaway: if you ever signed in to Galaxy with GitHub, remove its access in GitHub settings now.

🔗 [StepSecurity](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure)

## 6. Developers use AI widely and trust it cautiously

In Stack Overflow's 2026 survey of more than 30,000 developers, only 17.2% said they do not use AI tools, but just 6.6% would trust them with important decisions. The most common answer, at 48%, was trusting AI when the result is easy to verify. That gap between use and trust is the finding to act on. Why it matters: using AI is now the norm, so the time has moved into checking its output, and tools that make verification cheap will win trust faster than tools that only claim accuracy. Takeaway: design workflows around review, not around the model being right.

🔗 [Stack Overflow](https://stackoverflow.blog/2026/12/29/the-results-of-the-2026-developer-survey-are-here/)

## Also worth a look

- Geoffrey Hinton called for banning publication of the weights of newer, stronger models and warned of a Chernobyl-scale AI disaster in 2027 — [TNW](https://thenextweb.com/news/geoffrey-hinton-ai-chernobyl-2027-open-weights-ban).
- AWS's Bedrock now hosts the same agent loop that powers Codex, in preview, under existing AWS logins and permissions — [AWS](https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview).
- Sony is emailing PlayStation owners about an AI-training privacy policy that took effect on 29 September and offers no specific opt-out — [The Verge](https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training).

## Sources scanned

Techmeme, Hacker News, Google, Claude Help Center, Axios, Scientific American, StepSecurity, Lava Security, Stack Overflow, TNW, AWS, The Verge.
