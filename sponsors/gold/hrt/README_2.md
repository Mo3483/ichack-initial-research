# HRT - Additional Research (Jan 2025)

## The Big Story: AI Bet Pays Off Massively

HRT has pivoted from pure latency arbitrage to AI-driven mid-frequency trading - and the results are staggering:
- **$8B revenue in 2024** (nearly doubled from 2023)
- **$3.7B in Q3 2025 alone** (up 81% YoY)
- On track for **$12B+ in 2025**

The thesis: "latency wars are over" - shaving microseconds matters less than statistical inference at scale. Their models predict "a little better than random" (~50.1% accuracy) but at massive scale, that edge prints money.

## Leadership Drama

**Oaz Nir's Departure (Jan 2025)**: One of the three founding partners quietly left. Sources suggest it coincided with exits from the options trading team. The remaining partners are Prashant Lal and Jason Carroll (described as "a core developer of legendary skill").

Notable: HRT won't be promoting anyone to replace him. Some insiders say the arrival of people from Two Sigma has affected the "collaborative and inclusive atmosphere."

**Jesse Cohen**: Runs the algo team. Made Goldman MD at 28. Algo engineers like him are "at the top of the tree" - HRT is explicitly a firm run by coders.

## Tech Deep Dive

**Google Cloud Partnership (July 2024)**: HRT uses GCP's Dynamic Workload Scheduler and Spot VMs for GPU access. They're running massive research workloads and trading simulations on NVIDIA GPUs.

**Blobby**: HRT built their own distributed filesystem because nothing else met their storage requirements for analyzing order book data.

**The Strategy**:
- Average holding time is now **5 minutes** (not sub-second like classic HFT)
- Focus on order book microstructure data: not just trades but quotes, cancelled orders, volumes
- Using neural networks that "consume all the data" - internet-scale ML since ~2014
- Their Head of AI (Iain Dunning, ex-DeepMind) says models are "not interpretable" - fully emergent

## Open Source / GitHub

HRT has a GitHub org (`github.com/hudson-trading`) with some interesting projects:
- **slang-server**: SystemVerilog language server
- **HeraclesQL**: Python DSL for writing alerts
- **netbox-nagios**: NetBox + Nagios integration
- **wwhrt-bookbuilder-workshop**: Women With HRT workshop materials - gives a taste of Core Developer work

## Culture Notes

**The Good:**
- "Built by coders, led by coders" - no job title called "trader", everyone codes
- Flat structure, rotation encouraged between teams
- £945k average pay in UK (2024)
- "You can show up to work as yourself"

**The Bad:**
- "Inevitable culture shift as HRT grew"
- Some complaints about lack of diversity and slow promotions
- Interview rated only 36% positive on Glassdoor
- Reports of junior interviewers (< 6 months tenure) conducting interviews

## Interesting Questions to Ask

1. **On the AI pivot**: "Iain Dunning said the latency wars are over - does that mean HRT is competing more with quant hedge funds now than with other HFT firms? How does the skillset you're looking for change?"

2. **On the culture shift**: "With Oaz Nir leaving and people coming from Two Sigma, how are you maintaining HRT's original collaborative culture as you scale?"

3. **On the tech**: "You built your own distributed filesystem (Blobby) because nothing else worked - what other infrastructure have you had to build from scratch, and do you ever open source these tools?"

4. **On the interview process**: "I've heard HRT rotates engineers across teams - how do you balance that flexibility with building deep domain expertise in specific markets?"

---
Sources: [Disruption Banking](https://www.disruptionbanking.com/2025/12/02/how-hudson-river-trading-is-breaking-records-in-2025/), [eFinancialCareers on Oaz Nir](https://www.efinancialcareers.com/news/oaz-nir), [eFinancialCareers on AI](https://www.efinancialcareers.com/news/hudson-river-trading-s-head-of-ai-said-the-era-of-whiteboard-quants-is-over), [Google Cloud Press](https://www.googlecloudpresscorner.com/2024-07-18-Google-Cloud-Enables-Hudson-River-Tradings-Automated-Trading-Evolution-with-High-Performance-Compute-and-AI-Infrastructure), [HRT GitHub](https://github.com/hudson-trading), [Glassdoor](https://www.glassdoor.com/Reviews/Hudson-River-Trading-Reviews-E470937.htm)
