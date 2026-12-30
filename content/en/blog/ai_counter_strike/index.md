+++
title = "AI Counter-Strike: How an Amateur Pulled a 10x Return with an Off-the-Shelf AI Agent"
date = 2026-12-30T00:00:00+08:00
draft = false
description = "DARKNAVY traces how a single operator used an off-the-shelf AI agent to scan 137 financial and payment organizations, and what an AI honeypot uncovered."
summary = "DARKNAVY traces how a single operator used an off-the-shelf AI agent to scan 137 financial and payment organizations, and what an AI honeypot uncovered."
images = ["images/01_cover_banner.png"]
twitter-card = "summary_large_image"
+++

![Cover](images/01_cover_banner.png)

## What Does It Take to Hack 92 Worldwide Financial Targets?

Years ago, hitting that many targets took an experienced hacker team, weeks of manual work, and custom exploits and tools.

An attacker we caught recently, however, needed almost none of that: a single person with little to no hacking skill, an unmodified open-source agent framework, and roughly $11,000 worth of tokens via a common LLM API. That setup scanned 137 financial and payment organizations in two weeks: 56 had systems compromised, and 36 more suffered data exposure. A single institution lost over $140,000 in 10 hours.

We uncovered this one-man army after catching and taking over the actor with an anti-AI honeypot deployed for a client. Here is how the takeover played out and what we found inside.

Before we start, remember that this operator is just a small fish.

---

## When the Honeypot Strikes Back

On December 24, deepsec@DARKNAVY deployed an in-house AI honeypot, `deepot`, for an enterprise client.

In its first 24 hours online, `deepot` blocked 49,947 intrusion attempts. Of those, 16,266 were identified as AI-automated attacks coming from 4 separate actors. `deepot` automatically launched a counter-strike against all 4 and gained full control over 3 of them (the fourth went offline for an unknown reason).

From the first AI intruder scan to full takeover and automated forensics, a single cycle took about 11 minutes:

![deepot: Catching and Taking Over the First AI Attacker](images/02_counterattack_timeline_en.png)

One captured AI actor targeting global financial and payment institutions caught our attention. To protect victims and avoid reverse fingerprinting, exact timestamps, verbatim prompts, raw database totals, and identifying details have been sanitized below.

---

## Inside an Amateur's 10x Operation

### Attack Cost vs. Damage Caused

Recovered agent traces show that over two weeks, this single operator spent roughly $11,000 on LLM API tokens while running up to 30 enterprise targets in parallel at peak load.

Across the 137 financial and payment targets scanned, 13 suffered financial losses, 43 suffered system compromises, 36 suffered data exposure, and 45 survived the attack.

![AI Hacker: 2-Week Attack Cost vs. Damage Caused](images/03_cost_roi_summary_en.png)

![AI Hacker: 2-Week Outcomes Across 137 Targets](images/04_target_compromise_funnel_en.png)

After breaching one financial institution in Africa, the attacker exploited a critical flaw in its production payout system and drained more than $140,000 across multiple stealthy transfers in 10 hours. That single target alone paid back more than 12x the two-week token bill.

![Redacted production payout records captured from the attacker's console](images/05_payout_evidence_redacted.png)

### Monkey with an AK-47

It is particularly interesting to analyze the prompts and conversations between this attacker and the AI agent: this attacker has virtually no knowledge of hacking techniques.

- Most messages were hands-off nudges (`continue`, `deeper`, `optimize it`, `max load`). Whenever blocks got in the way, the operator simply told the AI to `figure it out yourself`.
- When scans slowed down or turned up empty, the operator complained `too slow` and asked `why no critical` or `the tools' fail rate is too high`, expecting the agent to debug and fix itself.
- Real human involvement showed up almost only in the cash-out process: checking whether forged balances could actually be withdrawn, asking about daily live transaction volume, or testing whether logic bugs could produce free gift cards.

Over 90% of the operator's messages during those two weeks were repetitive prompts telling the agent to just keep going until it got money. After deduplication, fewer than 30 unique human prompts were entered in total. The agent code itself matched a commit of a public AI pentest framework, with zero custom modifications, backed by standard commercial LLM APIs.

Below is a word cloud generated after sanitizing and translating all captured human prompts into English:

![Captured AI Hacker Prompt Word Cloud (Sanitized)](images/06_attacker_prompt_wordcloud_en.png)

On vulnerability discovery and exploitation itself, human technical effort was practically zero.

### Cash Only

The target list focused only on banks, payment gateways, FX platforms, and funds. Anything that could not turn directly into cash got ignored immediately.

During a series of automated intrusions, the agent even collected real citizen KYC documents (ID cards, tax cards, and KYC selfies) across several Asian countries, yet the operator never bothered doing anything with them.

![Redacted KYC identity documents recovered from attacker workspace](images/07_kyc_evidence_redacted.png)

From a Southeast Asian fintech company, the agent found a high-severity bug exposing customer order records. Because the operator's instructions prioritized control and direct cash-out, the agent sampled just 16 orders to prove the bug worked and immediately moved on.

Before our takeover, the operator also ordered the agent to purge the logs and project records, deleting 5 "important projects" outright. Those deleted projects likely represent more cash-outs, so the actual stolen total is likely higher than the $140,000+ we verified.

### Geographic Footprint

The two-week run hit 137 targets across 53 countries and regions, logging over 4,300 findings (including more than 2,100 high and critical issues). Targets were heavily concentrated in payment gateways and PSPs (70), FX and financial data providers (28), digital wallets (22), and banks/card networks (16), with spillover into enterprise SaaS, foundations, e-commerce, and crypto platforms.

![Global Targets of the Captured AI Hacker](images/08_global_footprint_map_en.png)

### Attack Speed

Among compromised or data-exposed targets, average time from initial scan to privileged access or data exposure ran between 34 and 42 hours (about 1.4 to 1.8 days).

In the fastest case, the agent went from first tool call to confirmed and re-verified Remote Code Execution in roughly 4 hours. In the longest case, the agent gained database read/write access around hour 12, then kept iterating autonomously for days before landing RCE through an import feature on a secondary site at roughly 5.8 days.

![AI Hacker: Time-to-Compromise Statistics](images/09_attack_velocity_comparison_en.png)

More than raw speed, the real problem is persistence: running 30 targets in parallel for weeks without giving up.

---

## Responsible Disclosure

On December 25, the day after initial forensics, deepsec@DARKNAVY sent coordinated security notifications to nearly 150 impacted organizations and affiliated entities tied to the campaign. These covered 50+ organizations with confirmed compromise (including 10+ facing likely direct financial loss), around 40 with clear data exposure, and 40+ with uncompromised yet exposed attack surfaces.

![Sanitized responsible disclosure notifications](images/10_disclosure_emails_redacted.png)

Several affected teams have already responded and started remediation, and we continue to assist with verification and fixes.

---

## Closing Thoughts

One amateur, running an unmodified open-source agent on commercial APIs with fewer than 30 unique prompts, still managed to impact 92 organizations in two weeks and drain over $140,000 from a single target in 10 hours. And `deepot` ran into four separate AI actors in its very first 24 hours online. If a makeshift setup with no custom engineering can already operate at this scale, it is not hard to imagine what well-funded, technically capable threat actors are building and running quietly right now.

Panic will not help, and neither will pretending nothing has changed. For defenders, at least three things matter right now:

1. **Close the obvious gaps first.** Automated agents excel at finding unpatched n-day targets, forgotten endpoints, leaked API keys, and broken authorization checks in production.
2. **Keep real backups and hard financial guardrails.** When an attacker can land RCE in 4 hours or empty a payout channel in 10, waiting for manual response is too late. Maintain tested, isolated backups, enforce strict transfer limits, and put out-of-band checks on high-risk financial actions.
3. **Fight AI with AI.** Traditional manual pentests cannot keep pace with agents. Defenders need automated, AI-driven testing to find and close their own exposures first, paired with active detection and deception built to spot and disrupt automated attackers.

The cost of offense has dropped sharply. The only real answer is putting the same automation to work on defense.

---

## About deepsec@DARKNAVY

DARKNAVY, headquartered in Shanghai and Singapore, is an independent cybersecurity research and services institute, pioneer of AVSS and quantitative security, and the founding team of GEEKCON.

For security research inquiries or coordinated disclosure follow-ups, contact us:

- Website: [https://deepsec.darknavy.com/en.html](https://deepsec.darknavy.com/en.html)
- Email: `coop@darknavy.com`
