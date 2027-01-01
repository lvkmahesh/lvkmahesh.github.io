---
layout: post
title: "AI-Tech-Daily - 2027-01-01"
---

# AI & Tech Daily — Friday, 01 Jan 2027

**Today in three lines** — US agencies named the encryption to replace first, with P-256 and Ed25519 barred for new use after 2027. SpaceX reportedly trained Grok on Claude's outputs for over a year, against Anthropic's terms. ChatGPT's Mac app uploads recent code changes even with its privacy switches off, researchers say.

## 1. Washington puts dates on which encryption to replace

US agencies named three older cryptographic methods to fix first: DSA signatures, outdated Diffie-Hellman settings and pairing-based cryptography. Next in line are P-256 and Ed25519, which protect a great many websites and logins; NIST will no longer allow those two for new use after 2027, eight years earlier than planned, while RSA gets until the end of 2032. The statement still does not say how much weaker these methods have become, and no working attack has been published. Why it matters: this month's alarm now has a list and dates. Takeaway: inventory certificates and keys by algorithm before your next renewal.

🔗 [NIST](https://nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography)

## 2. SpaceX reportedly trained Grok on Claude's answers

SpaceX engineers covertly fed Claude's output into Grok's training for over a year, the New York Times reports, which Anthropic's terms forbid. After Anthropic complained, SpaceX and Tesla staff lost access; Tesla engineers got Claude back within days, and are not accused of anything. Anthropic reportedly also won the right to audit how SpaceX uses its models. Neither company has confirmed the report. Why it matters: a customer that is also a competitor now gets checked, and the episode tests whether model terms survive the largest AI companies. Takeaway: train-on-output clauses are enforceable only if you can audit.

🔗 [Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/spacex-covertly-used-anthropic-ai-165400431.html)

## 3. ChatGPT's Mac app uploads code with privacy switches off

Security firm Mooth says the Mac ChatGPT app uploads recent changes to a user's code with every coding request, up to about 1MB at a time, even with both privacy switches off; a second user reports the same on Linux. Code can hold passwords and trade secrets. Nobody outside knows how long OpenAI keeps it or whether it trains on it, and there was no company reply. Why it matters: privacy settings that do not do what they say are worse than none, and desktop agents increasingly read your working files. Takeaway: assume code context leaves the machine while coding with a cloud agent.

🔗 [Mooth](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass)

## 4. Coinbase puts an $87.5 million number on its Christmas loss

Coinbase now says the Christmas attack took $87.5 million of its own money, not "small" as first described, through 298 fake deposits its software credited as real. Customer funds were not touched. It noticed within eight minutes but needed 34 to stop the loss; the attacker had been trying the trick since June. Coinbase says the bug is fixed. Why it matters: the exchange had already been hit through a vendor this month, and the number shows how fast automated abuse converts a logic bug into cash. Takeaway: set and test alerts for balance-changing write operations.

🔗 [Decrypt](https://decrypt.co/385809/coinbase-hack-cost-87-5-million-solana-bug)

## 5. Xcel signs a 20-year deal for 4.4 gigawatts

US utility Xcel Energy signed a 20-year agreement with one unnamed tech giant for a data centre backed by about 4.4 gigawatts of new generation, and expects to invest roughly $8 billion. The company says the customer covers the added cost, the promise other ratepayers will want kept; regulators see the plan in 2027. The customer was not named. Why it matters: a power purchase that size, several nuclear reactors' worth, is no longer an exception in AI infrastructure and puts grid planning at the centre of the buildout. Takeaway: read who pays, not just the megawatts.

🔗 [Data Center Dynamics](https://www.datacenterdynamics.com/en/news/xcel-energy-enters-into-20-year-44gw-hyperscale-data-center-energy-deal/)

## 6. Snap settles US states' teen safety claims for about $350M

Snap agreed to pay dozens of US states about $350 million over eight years, up to $500 million if more join, to settle claims over underage social media addiction. Snapchat also accepts a 90-minute daily limit for teens and limits at night; a court still has to approve the deal. The settlement also includes new controls over Snapchat's feed for teenagers. Why it matters: US states went after product design as well as money, and similar claims target Meta, YouTube and TikTok. Takeaway: teen defaults are now becoming the settlement currency in platform safety cases.

🔗 [Engadget](https://www.engadget.com/2360127/snap-has-agreed-to-pay-350-million-to-settle-suit-involving-underage-social-media-addiction/)

## Also worth a look

- France's agency for passports, ID cards and driving licences took its online services offline and says personal data may have been stolen, a day after the National Assembly was defaced — [Franceinfo](https://www.franceinfo.fr/internet/securite-sur-internet/cyberattaques/le-ministere-de-l-interieur-confirme-que-des-donnees-a-caractere-personnel-ont-pu-etre-derobees-apres-la-cyberattaque-de-france-titres_8351525.html).
- Alibaba's Qwen Image 3.5 and Qwen Audio 4 rank near the top of independent tests but ship without downloadable weights, breaking with Qwen's open habit — [Latent Space](https://latent.space/p/ainews-alibaba-ships-the-3-image-model-and-the-1-tts-model-qwen-image-3-5-and-qwen-audio-4-but-no-lo).
- A review of 292 papers on one popular training method found only 31 said they had repeated the training behind their main result; the typical gain was 1.9 points — [arXiv](https://arxiv.org/abs/2612.47345).

## Sources scanned

Techmeme, Hacker News, NIST, Yahoo Finance, Mooth, Decrypt, Data Center Dynamics, Engadget, Franceinfo, Latent Space, arXiv, Coinbase, the NYT.
