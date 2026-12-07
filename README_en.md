# The Edge of Intelligence — Why Open-Weight AI Will Move from Cloud to Your Device, and What It Means for Business and Society
**The Edge of Intelligence —** <br>
**AIがあなたのデバイスで動く時代：クラウドの終わりと、エッジの始まり**

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Language](https://img.shields.io/badge/Language-English%20%7C%20Japanese-blue)](docs/)

<p align="left">
  <img src="./assets/cover_ogp.png" width="80%">
</p>

---

> **Definition**
>
> **This book** is a structural analysis by Satoshi Yamauchi (山内怜史), AI
> Strategist, arguing that the benchmark performance gap between
> open-weight and proprietary LLMs vanished during a 10-architecture
> release wave in early 2026, shifting competition from "which model is
> smartest" to "where inference runs and who controls the data." As stated
> in the conclusion: "Once frontier-grade intelligence becomes
> reproducible, small, cheap, fast, and private, intelligence moves
> irreversibly from the cloud to the edge — to your device."
>
> *Author & full catalog: [github.com/Leading-AI-IO](https://github.com/Leading-AI-IO)*

---

## 📖 Overview

In just eight weeks between January and February 2026, ten major open-weight LLM architectures were released.<br>
GLM-5 recorded benchmark scores on par with GPT-5.2 and Claude Opus 4.6.<br>
Step 3.5 Flash surpassed DeepSeek V3.2 — a model three times its size.

**The performance gap between proprietary models (AI models developed and served behind closed doors by companies, such as GPT and Claude)<br>
and open-weight models (AI models whose core trained "weights" are publicly available,<br>
allowing anyone to download and run them) has already vanished.**

The structural change triggered by this fact goes far beyond "more model choices."<br>
The axis of competition is shifting from **"which model is smartest" to "where inference is executed and who controls the data."**

This book unpacks this structural shift from four perspectives:

- **Evidence of performance convergence** — Why the gap has vanished now
- **The new axes of competition** — Efficiency, speed, on-device, privacy
- **Enterprise strategy implications** — The new concept of an Inference Location Portfolio
- **Irreversible consumer behavior change** — From subscription fatigue to the irreversible migration to on-device AI

In the final chapter, all of these are connected to the author's Depth & Velocity (D&V) methodology,<br>
charting a new horizon for business development in the Edge AI era.

---

## 🏗️ Structure

This book comprises four parts plus a conclusion.

### Part 1: The Convergence — Structural Evidence That the Performance Gap Has Vanished

| Theme | Content |
|-------|---------|
| The Spring 2026 Explosion | 10 architectures in 8 weeks: GLM-5, Kimi K2.5, Step 3.5 Flash, Qwen3-Coder-Next, and more |
| Benchmark Convergence | Verified across three axes: AI Index, Vectara Hallucination Leaderboard, SWE-Bench Pro |
| Residual Value of Proprietary APIs | The shift from "performance premium" to "reliability premium" |
| Democratization of Scaling Laws | Frontier performance has become a reproducible engineering achievement |

### Part 2: The New Battleground — Efficiency, Speed, and On-Device as the New Axes of Competition

| Theme | Content |
|-------|---------|
| Inference Efficiency (Tokens/sec per Dollar) | Step 3.5 Flash: 100–350 tok/sec with 262K context. 11B active retaining 196B knowledge |
| On-Device Feasibility | Nanbeige 4.1 3B demonstrated on smartphone. Workstation and laptop already production-ready |
| Architectural Innovation | Simultaneous maturation of Mixture-of-Experts (MoE), Multi-Token Prediction (MTP), Sliding Window Attention (SWA), and Quantization |
| Privacy and Data Sovereignty | The psychologically unbridgeable gap between "managed securely" and "never sent in the first place" |

### Part 3: Enterprise Implications — Five Structural Shifts Rewriting Enterprise AI Strategy

| Theme | Content |
|-------|---------|
| Shift 1 | From "which model" to "where to run inference" — simultaneously determining data residency, IP, and financial structure |
| Shift 2 | From OpEx (API billing) to CapEx (inference infrastructure investment) — Lenovo TCO analysis: breakeven under 4 months, up to 18× cost advantage |
| Shift 3 | Reassessing vendor lock-in risk — from "an acceptable necessity" to "a risk of strategic negligence" |
| Shift 4 | Inference Location Portfolio (three-tier design of Cloud API / On-Premise / Edge with dynamic optimization) |
| Shift 5 | From model performance to Context Engineering — structural alignment with Palantir's ontology strategy |

### Part 4: The Consumer Shift — Five Forces Driving the Irreversible Migration to On-Device AI

| Theme | Content |
|-------|---------|
| Force 1: Subscription Fatigue | When the marginal cost of on-device AI is zero, $20/month becomes "a luxury I can live without" |
| Force 2: The Instinct for Privacy | The most important questions people ask AI are the ones they least want anyone else to know about |
| Force 3: The Irreversibility of Latency | Users who experience instant response cannot go back to cloud latency. Speed expectations move in one direction only |
| Force 4: Offline Availability | For billions of people in the Global South, on-device AI is the only option |
| Force 5: The Sense of Ownership | The psychological ownership of "my AI, running on my device" is more powerful than any TCO calculation |
| Flywheel | The five forces reinforce one another and all act irreversibly in the same direction |

### Conclusion: The D&V Perspective on the Edge AI Era

| Theme | Content |
|-------|---------|
| Redefining Depth | Model performance has been democratized. The new Depth is structuring your organization's proprietary data and Context Engineering |
| Redefining Velocity | From "speed of adopting the latest API" to "speed of deploying intelligence to the edge" |
| Ecosystem Connections | A system of six open-source knowledge repositories that cross-reference one another |
| Closing Words | Technology makes it possible, economics makes it rational, society demands it. This migration cannot be stopped |

---

## 📄 Documents

| File | Language | Content |
|------|----------|---------|
| [Full Text (Japanese)](./docs/ja/the_edge_of_intelligence_jp.md) | 🇯🇵 Japanese | Full text (Part 1–4 + Conclusion) |
| [Full Text (English)](./docs/en/the_edge_of_intelligence_en.md) | 🇺🇸 English | Full text (Part 1–4 + Conclusion) |

---

## 🔑 Core of This Book

### Core Thesis

The benchmark performance gap between open-weight LLMs and proprietary models has effectively vanished.<br>
The question is no longer "which model is best" but<br>
**"where inference is executed and who controls the data."**<br>
The answer will determine the trajectory of enterprise AI strategy and consumer technology for the next decade.<br>

This book argues that economic, psychological, and technological structural forces<br>
make edge AI and on-device inference not merely **"possible" but "inevitable."**

### Inference Location Portfolio (Three-Tier Model)

| Tier | Deployment | Use Case | Example Models |
|------|------------|----------|----------------|
| Tier 1 | Cloud API | Highest-accuracy decisions, instant access to latest models, experimental workloads | GPT-5.2, Claude Opus 4.6 |
| Tier 2 | On-Premise / Private Cloud | Confidential data processing, regulatory compliance, predictable high-volume workloads | GLM-5 (744B MoE), Qwen3.5 class |
| Tier 3 | Edge / On-Device | Real-time operations, offline environments, factories, retail, vehicles | Nanbeige 4.1 3B class, quantized 7B–14B |

### Consumer Flywheel

Subscription fatigue (economic motive)
→ User tries on-device AI
→ Experiences the comfort of privacy
→ Gets accustomed to instant response
→ Discovers it works offline
→ A sense of "my own AI" takes root
→ Cancels cloud AI subscription
→ Commitment to on-device deepens further

**Once this flywheel begins to turn, a structural return to cloud AI becomes extremely unlikely —<br>
because all five forces act in one direction only.**

---

## 📊 Evidence Base: The Spring 2026 Open-Weight Explosion

| Model | Total Parameters | Active Parameters | Performance Level |
|:------|:-----------------|:-------------------|:------------------|
| GLM-5 | 744B | 40B | On par with GPT-5.2 xhigh and Claude Opus 4.6 |
| Kimi K2.5 | 1T | 32B | Frontier-class at launch |
| Step 3.5 Flash | 196B | 11B | Surpasses DeepSeek V3.2 (671B), 3× throughput |
| Qwen3-Coder-Next | 80B | 3B | Approaches Claude Sonnet 4.5 on SWE-Bench Pro |
| MiniMax M2.5 | 230B | N/A | #1 open-weight model by usage on OpenRouter |
| Nanbeige 4.1 3B | 3B | 3B (dense) | Dramatically surpasses same-size models from one year prior |

**Primary source:** Sebastian Raschka, "A Dream of Spring for Open-Weight LLMs" (February 25, 2026), and others<br>
**Independent benchmarks:** AI Index (artificialanalysis.ai), Vectara Hallucination Leaderboard (HHEM-2.3), SWE-Bench Pro (SEAL, Scale AI)

---

## 🔗 Related Projects

This book is positioned as the sixth work in the author's open-source knowledge repository ecosystem.<br>
Each repository stands as an independent work while cross-referencing the others to compose a holistic picture of business strategy in the AI era.

| Project | Description | Connection to This Book |
|---------|-------------|------------------------|
| **The AI Strategist** | Defining the AI Strategist role with practical frameworks for the BTC intersection | [GitHub](https://github.com/Leading-AI-IO/the-ai-strategist) |
| **Depth & Velocity** | A methodology for new business development in the generative AI era | [GitHub](https://github.com/Leading-AI-IO/depth-and-velocity) |
| **The Silence of Intelligence** | Systematizing Anthropic CEO Dario Amodei's philosophy — Industry Anatomy Series #2 | [GitHub](https://github.com/Leading-AI-IO/the-silence-of-intelligence) |
| **The Anatomy of Anthropic** | A comprehensive dissection of Anthropic's strategy, products, research, and safety | [GitHub](https://github.com/Leading-AI-IO/the-anatomy-of-anthropic) |
| **The Palantir Impact** | Dissecting Palantir Foundry's ontology strategy — Industry Anatomy Series #1 | [GitHub](https://github.com/Leading-AI-IO/palantir-ontology-strategy) |
| **What They Won't Teach You** | What the AI-advantaged generation won't teach you about AI and the "Thinking OS" | [GitHub](https://github.com/Leading-AI-IO/what-they-wont-teach-you) |
| **The Redesign of Design Strategy** | Redefining design strategy, including a structural analysis of IDEO's decline | [GitHub](https://github.com/Leading-AI-IO/design-strategy-in-the-ai-era) |
| **The Orchestrator** | The first-ever definition of the rarest role in the AI era | [GitHub](https://github.com/Leading-AI-IO/the-orchestrator-in-the-ai-era) |
| **Advertising, Redesigned** |  Why AI will transform advertising from intrusion to a gentle, welcome proposal | [GitHub](https://github.com/Leading-AI-IO/advertising-redesigned) |
| **The AI Organization** | The root cause of AI failure is not technology. Organizational theory for the AI era | [GitHub](https://github.com/Leading-AI-IO/the-ai-organization) |
| **The Structural Shift from SaaS** | SaaS Is Dead: The Structural Shift from SaaS to Service-as-a-Software | [GitHub](https://github.com/Leading-AI-IO/saas-is-dead-the-next-ai-business-model) |
| **The 10:80:10 Principle** | The optimal balance for human-AI synergy:「10:80:10」in the AI era. | [GitHub](https://github.com/Leading-AI-IO/the-10-80-10-principle)  |
| **A Trillion Dollars and a Firebomb** | The Parallel Realities of the AI Era | [GitHub](https://github.com/Leading-AI-IO/a-trillion-and-a-firebomb) |
| **The End of the Attention Economy** | The End of the Attention Economy. What Should the Next SNS Look Like? | [GitHub](https://github.com/Leading-AI-IO/the-attention-economy-is-over)  |
| **The Growth Engine of Anthropic** | Decoding the $1T Trajectory | [GitHub](https://github.com/Leading-AI-IO/the-growth-engine-of-anthropic)  |
| **The Agentic Commerce Economy** | When AI Agents Buy, the Advertising Model Paradigm Shift | [GitHub](https://github.com/Leading-AI-IO/agentic-commerce-economy)  |
| **Will ai break the planet** | The AI Infrastructure Boom and the Race Against the Climate's Point of No Return | [GitHub](https://github.com/Leading-AI-IO/will-ai-break-the-planet)  |
| **The-forward-deployed-shift** | The Forward Deployed Shift — Where Value Survives When "Building" Is Over | [GitHub](https://github.com/Leading-AI-IO/the-forward-deployed-shift)  |
| **Frontier-Grade Open Weights** | They Matched the Frontier. But No One Can Hold Them | [GitHub](https://github.com/Leading-AI-IO/frontier-grade-open-weights)  |
| **Earned-ai-model-optionality** | AI Models Are Switchable. But Only for Companies That Made Them So | [GitHub](https://github.com/Leading-AI-IO/earned-ai-model-optionality)  |
| **Us-china-ai-competition** | The Layers of US-China AI Competition — What is being decided is not who is stronger, but who writes the terms | [GitHub](https://github.com/Leading-AI-IO/us-china-ai-competition)  |
| **The China AI Registry** | The five Chinese AI models you can name are under 1% of the ones China counts | [GitHub](https://github.com/Leading-AI-IO/the-china-ai-registry)  |
| **The AI Forecast Registry** | The AI Forecast Registry — Recording What Was Predicted, Before It Resolves | [GitHub](https://github.com/Leading-AI-IO/the-ai-forecast-registry)  |
| **the Japan Breach Registry 2026** | The Japan Breach Registry 2026 | [GitHub](https://github.com/Leading-AI-IO/the-japan-breach-registry-2026)  |
| **Enterprise Security in The AI Era** | Where the Patch Ends — Reading Enterprise Security in the AI Era from the World’s Proposals | [GitHub](https://github.com/Leading-AI-IO/enterprise-security-in-the-ai-era)  |
| **User Interface in the AI Era** | User Interface in the AI Era: Redefining the Relationship Between Humans and AI | [GitHub](https://github.com/Leading-AI-IO/user-interface-in-the-ai-era)  |

---

## 👤 Author

**Satoshi Yamauchi**
* **Business Designer & AI Strategist at SunAsterisk.inc**
* **Founder / AI Strategist at Leading.AI**
* This project is part of the research by Leading.AI.<br>

* [📒 Read my insights on Note](https://note.com/satoshi_yamauchi)
* [🌐 Visit Leading.AI Official Website](https://www.leading-ai.io/)

---

## 📝 License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).<br>
© 2026 Satoshi Yamauchi / Leading AI — Licensed under CC BY 4.0
