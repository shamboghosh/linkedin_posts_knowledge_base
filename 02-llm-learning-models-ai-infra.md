# LinkedIn Knowledge Base — Part 2: LLM Learning, Open Models, Tools & AI Infrastructure

> Source: Shambo Ghosh's LinkedIn saved posts (knowledge posts only). Captured 18 Dec 2026.
> 20 posts in this file. Short links (lnkd.in) are kept as they appeared in the post.

## Contents
1. [Learn how LLMs work from scratch: 4 free resources](#1-learn-how-llms-work-from-scratch-4-free-resources)
2. [MiniMind: train a 64M-parameter LLM in ~2 hours](#2-minimind-train-a-64m-parameter-llm-in-2-hours)
3. [LLM roadmap GitHub repo](#3-llm-roadmap-github-repo)
4. [Stanford LLM / GenAI lecture series](#4-stanford-llm--genai-lecture-series)
5. [Free Harvard AI lectures](#5-free-harvard-ai-lectures)
6. [10 must-read research papers for AI engineers](#6-10-must-read-research-papers-for-ai-engineers)
7. [Who to follow to learn AI, by skill](#7-who-to-follow-to-learn-ai-by-skill)
8. [Interactive production-ML & agentic-analytics explorers](#8-interactive-production-ml--agentic-analytics-explorers)
9. [awesome-llm-apps: 100+ agents, skills & RAG apps](#9-awesome-llm-apps-100-agents-skills--rag-apps)
10. [LLM Engineer Toolkit: 120+ libraries by category](#10-llm-engineer-toolkit-120-libraries-by-category)
11. [FreeLLMAPI: ~7.4B free tokens/month via one endpoint](#11-freellmapi-74b-free-tokensmonth-via-one-endpoint)
12. [VoiceStudio: local open-source alternative to ElevenLabs](#12-voicestudio-local-open-source-alternative-to-elevenlabs)
13. [RustXNG: self-hosted web search + scraping for agents](#13-rustxng-self-hosted-web-search--scraping-for-agents)
14. [NVIDIA Auto Ontology: semantic layer for text-to-SQL agents](#14-nvidia-auto-ontology-semantic-layer-for-text-to-sql-agents)
15. [NVIDIA Molt: single-file RL framework](#15-nvidia-molt-single-file-rl-framework)
16. [NVIDIA NVKE & NVKR: Kubernetes for GPU/AI workloads](#16-nvidia-nvke--nvkr-kubernetes-for-gpuai-workloads)
17. [Self-hosting Qwen 4 (35B-A3B) on one GPU with vLLM](#17-self-hosting-qwen-4-35b-a3b-on-one-gpu-with-vllm)
18. [Apple Mac as AI inference infrastructure](#18-apple-mac-as-ai-inference-infrastructure)
19. [Post-quantum cryptography migration](#19-post-quantum-cryptography-migration)
20. [Claude Certified Architect: free prep roadmap](#20-claude-certified-architect-free-prep-roadmap)

---

## 1. Learn how LLMs work from scratch: 4 free resources

**Source:** Mayank A. — [post](https://www.linkedin.com/feed/update/urn:li:activity:7539517376279601152/)

### Overview
A four-step learning path from a tiny pure-Python GPT to low-level C inference.

### Details
1. **Andrej Karpathy, microgpt**: a complete GPT in ~200 lines of pure Python, trained on 32,000 names to generate new ones; walks through autograd, attention and the training loop. You change what it learns by editing a text file. https://lnkd.in/dPgpsc7V
2. **Hugging Face, Byte-Pair Encoding**: implement and train a BPE tokenizer in Python using just four sentences. https://lnkd.in/dZX9cBAe
3. **Jay Mody, GPT in 60 Lines of NumPy**: GPT-2 forward pass from scratch (embeddings, multi-head attention, layer norm, transformer blocks), then load real GPT-2 weights. https://lnkd.in/drgFha-p
4. **Andrej Karpathy, llama2.c**: Llama 2 inference in a single C file, with a 60 MB TinyStories model that runs on CPU. https://lnkd.in/dqV4iYSq

### Use cases
- A structured self-study path: training → tokenization → architecture → inference.

---

## 2. MiniMind: train a 64M-parameter LLM in ~2 hours

**Source:** Dr. Alvaro Cintas — [post](https://www.linkedin.com/feed/update/urn:li:activity:7527836898493505536/)

### Overview
MiniMind is a 64M-parameter language model (~1/2700 the size of GPT-3) built so anyone can see how an LLM is made end to end, on a single consumer GPU (e.g., RTX 3090).

### Details
Full training pipeline in plain PyTorch, with no high-level libraries hiding the important parts:
1. Data cleaning and pretraining
2. Supervised fine-tuning (SFT)
3. LoRA
4. Preference training with DPO
5. RL with PPO and GRPO
6. Tool use and agentic RL
7. Model distillation
- Vision, multimodal and diffusion variants are also available.

### Use cases
- Learning what happens beneath an LLM API by training one yourself.

### Resources
- https://lnkd.in/e6YBd8Gx

---

## 3. LLM roadmap GitHub repo

**Source:** Karan Lakhani — [post](https://www.linkedin.com/feed/update/urn:li:activity:7533753967860813824/)

### Overview
A free GitHub roadmap that takes you from "I can call an LLM API" to understanding how LLM systems are trained, adapted, deployed and secured.

### Details
Topics: transformer architecture; tokenization and attention; pre-training; SFT with LoRA/QLoRA; preference alignment (DPO, GRPO, PPO); LLM APIs and local inference; embeddings and vector DBs; RAG pipelines and evaluation; advanced RAG and query construction; agents, tools and MCP; inference optimization; deployment and security.
- Practical material: QLoRA, LoRA hyperparameters, chat templates, GGUF, quantization, fine-tuning workflows; notebooks and references.

### Resources
- https://lnkd.in/gjSdiVrs

---

## 4. Stanford LLM / GenAI lecture series

**Source:** Brij Pandey — [post](https://www.linkedin.com/feed/update/urn:li:activity:7525297391600627712/)

### Overview
A nine-session Stanford lecture series, recommended as a step-by-step mini-bootcamp on LLMs and generative AI.

### Details
Watch in order:
1. Transformer Fundamentals — https://lnkd.in/gaaRDexT
2. Transformer Models + Practical Tricks — https://lnkd.in/gy4FUwNY
3. Transformers → Large Language Models — https://lnkd.in/gsPiCrEU
4. How LLMs Are Trained — https://lnkd.in/gvHJvgqP
5. Tuning & Adaptation — https://lnkd.in/g6kgtPKR
6. Reasoning in LLMs — https://lnkd.in/gAACSUG6
7. Agentic LLMs (tools, planning, workflows) — https://lnkd.in/gVm6js9z
8. Evaluation — https://lnkd.in/gJhbFQ4s
9. Recap + what's trending — https://lnkd.in/g5JMNTsf
- Tip: one lecture at a time, take notes, and run a small experiment after each.

---

## 5. Free Harvard AI lectures

**Source:** Basia Kubicka — [post](https://www.linkedin.com/feed/update/urn:li:activity:7526284692678033409/)

### Overview
A list of free Harvard and CS50 lectures on generative AI, prompt engineering, system prompts and RAG.

### Details
- **Harvard lectures:**
  1. Introduction to Generative AI — https://lnkd.in/e9rWNjBE
  2. Prompt Engineering — https://lnkd.in/e5nekvS2
  3. Beyond Chatbots: System Prompts, RAG — https://lnkd.in/exsX5tP7 (*start here if short on time*)
  4. Generative AI in Teaching & Learning — https://lnkd.in/erdwPRvu
  5. Teaching with AI in the Classroom — https://lnkd.in/eWXskwWG
  6. The Basics of Generative AI — https://lnkd.in/eSCJ62Bi
- **Bonus deep dives:** CS50x 2025 AI Lecture (https://lnkd.in/eYg6vdCr); CS50 AI/Prompt Engineering (https://lnkd.in/eJH4DWQR); GPT-4: How It Works (https://lnkd.in/eeh7QXUM); LLMs and the End of Programming (https://lnkd.in/e3JbSFi7).
- The post's point: system prompts and RAG separate people who *use* AI from people who *build* with it.

---

## 6. 10 must-read research papers for AI engineers

**Source:** Parth Gajmal — [post](https://www.linkedin.com/feed/update/urn:li:activity:7526186260483461120/)

### Overview
Ten foundational papers for AI/GenAI engineer interview prep, each mapped to the concept it introduced.

### Details
| # | Paper | Year | Concept | Link |
|---|-------|------|---------|------|
| 1 | Attention Is All You Need | 2017 | Transformer | https://lnkd.in/dff3a6aJ |
| 2 | LoRA | 2021 | Efficient fine-tuning | https://lnkd.in/dDrsZdUi |
| 3 | PEFT | 2023 | Parameter-efficient fine-tuning | https://lnkd.in/dhdZtmhb |
| 4 | An Image Is Worth 16x16 Words | 2020 | Vision Transformer (ViT) | https://lnkd.in/dcXCP8KB |
| 5 | Auto-Encoding Variational Bayes | 2013 | VAE | https://lnkd.in/d79fAEeh |
| 6 | Generative Adversarial Nets | 2014 | GAN | https://lnkd.in/dERcUbzY |
| 7 | BERT | 2018 | Bidirectional LMs | https://lnkd.in/drVTZ7bi |
| 8 | Latent Diffusion Models | 2021 | Stable Diffusion foundation | https://lnkd.in/dWE3wFNT |
| 9 | Retrieval-Augmented Generation | 2020 | RAG | https://lnkd.in/dTFMSuhe |
| 10 | Improving Language Understanding by Generative Pre-Training | 2018 | GPT-1 | https://lnkd.in/d_t64bvp |

**Interview focus areas:** self-attention and multi-head attention (Q, K, V); LoRA/QLoRA/PEFT/adapters; tokenization, embeddings, pre-training; RAG (chunking, vector DBs, retrieval, reranking); GANs, VAEs, diffusion.

---

## 7. Who to follow to learn AI, by skill

**Source:** Amit Rawal — [post](https://www.linkedin.com/feed/update/urn:li:activity:7526245187841351680/)

### Overview
Decide which skill you want first, then pick who to follow. The advice is one technical voice plus one voice tied to your work.

### Details
1. Understand how LLMs work: **Andrej Karpathy** — https://x.com/karpathy
2. Build applied AI skills: **Andrew Ng** — https://x.com/AndrewYNg
3. Think through AI at work: **Ethan Mollick** — https://x.com/emollick
4. Explore agent building: **Peter Steinberger** (OpenClaw) — https://x.com/steipete
5. Explore business ideas: **Greg Isenberg** — https://x.com/gregisenberg

---

## 8. Interactive production-ML & agentic-analytics explorers

**Source:** Andres Vourakis — [post](https://www.linkedin.com/feed/update/urn:li:activity:7526275157552754689/)

### Overview
Free in-browser interactive tools for data scientists: open a real system, follow a scenario step by step, and see how the pieces connect, what breaks and what catches it.

### Details
- **Production ML:** Anatomy of a Production ML System (20 min) https://lnkd.in/d9QWW53N; ML Project Structure (15 min) https://lnkd.in/dTUE2ZCC; Data Drift Simulator (15 min) https://lnkd.in/d4wbrGVt
- **Agentic analytics:** Agentic Analytics System Map (20 min) https://lnkd.in/dtJF5_Yf; Evals, Step by Step (5 min) https://lnkd.in/dsVX5yhQ

### Use cases
- Upskilling data scientists on ML-in-production and agentic analytics as whole systems.

### Resources
- Full repo: https://lnkd.in/d-nixD-d

---

## 9. awesome-llm-apps: 100+ agents, skills & RAG apps

**Source:** Ved Prakash Meena — [post](https://www.linkedin.com/feed/update/urn:li:activity:7538419641178570752/)

### Overview
`awesome-llm-apps` (148K+ stars) collects 100+ open-source AI agents, skills and RAG apps that work with Claude, Gemini, GPT, DeepSeek, Llama, Qwen and others.

### Details
1. Agentic projects (travel, data, podcast) — https://lnkd.in/grJ9gDSs
2. Skills to improve your coding agent — https://lnkd.in/gq2scRu7
3. Agent teams (finance, recruitment) — https://lnkd.in/g2j55NNU
4. Voice agents (support calls, audio tours, claims) — https://lnkd.in/gpTJvA3C
5. MCP agents connected to GitHub, Notion, browser — https://lnkd.in/g6QvEG3i
6. RAG deep dive — https://lnkd.in/gpTe9xzi

### Use cases
- Reference implementations to fork for agent, voice or RAG projects.

---

## 10. LLM Engineer Toolkit: 120+ libraries by category

**Source:** Denis Bakanov — [post](https://www.linkedin.com/feed/update/urn:li:activity:7525622186007719936/)

### Overview
A GitHub list of 120+ open-source LLM libraries in 15 categories, each with a one-line note. Treat it as a shortlist, not a ranking.

### Details
| Category | Examples | Link |
|----------|----------|------|
| Training & fine-tuning | unsloth, TRL, Axolotl, torchtune | https://lnkd.in/ea3p7WzQ |
| App development (8 sub-layers) | LangChain, LlamaIndex, LiteLLM, mem0 | https://lnkd.in/eKF88N8i |
| RAG | Chonkie, Rerankers, sqlite-vec | https://lnkd.in/eB5tFgii |
| Inference | vLLM, llama.cpp, TensorRT-LLM | https://lnkd.in/ekJ-UdkK |
| Data extraction | Crawl4AI, Docling, LlamaParse | https://lnkd.in/eB-TR4PB |
| Agents | LangGraph, CrewAI, Pydantic AI, Browser Use | https://lnkd.in/eAyR3Q59 |
| Evaluation | Ragas, DeepEval, OpenAI Evals | https://lnkd.in/eGjmBWMN |
| Monitoring | Phoenix, Helicone, MLflow | https://lnkd.in/ee5UPZgx |
| Structured outputs | Instructor, Outlines, XGrammar | https://lnkd.in/eVj4CFeT |
| Safety | NeMo Guardrails, LLM Guard, Garak | https://lnkd.in/eaVup4jn |
- Also covers serving, prompts, synthetic data and embedding models.
- No benchmarks or star counts, so choosing is still on you. Sometimes the right choice is no framework: the author's team built one sales agent on the plain OpenAI SDK so the model couldn't skip or loop steps.

### Resources
- https://lnkd.in/ePZ9KnJB

---

## 11. FreeLLMAPI: ~7.4B free tokens/month via one endpoint

**Source:** Rajesh Mane — [post](https://www.linkedin.com/feed/update/urn:li:activity:7524772925615484928/)

### Overview
A local router that pools free tiers from many providers behind one OpenAI-compatible endpoint (~7.4 billion free tokens/month).

### Details
- Setup: (1) get free API keys (Google, Groq, Cerebras, …); (2) run FreeLLMAPI and add the keys; (3) point any OpenAI SDK at the local endpoint.
- When one provider's free tier runs out, requests fail over to the next.
- 635 free model endpoints from 34 providers: chat, embeddings, images, audio.
- Provider terms still apply; use a paid API for production.

### Use cases
- Learning, prompt testing and portfolio projects at zero cost.

### Resources
- https://lnkd.in/duF7HZhy

---

## 12. VoiceStudio: local open-source alternative to ElevenLabs

**Source:** Mayank A. — [post](https://www.linkedin.com/feed/update/urn:li:activity:7538626779222286337/)

### Overview
A free, open-source AI voice studio (128K stars) that runs on localhost and lets you choose the speech model and inference engine that suit your hardware.

### Details
- Models: OmniVoice (speech generation, 646 languages), Kokoro (lightweight TTS), Qwen3-TTS (voice design), Whisper-based models (transcription).
- Features: zero-shot voice cloning from a reference clip; voice design from natural language; timed multi-speaker video dubbing; audiobook narration; local dictation/transcription.
- Developer-friendly: an **OpenAI-compatible audio API at `localhost:3900`** plus an **MCP server**, so existing apps and agents can use local voice models. The post compares it to what Ollama did for local LLMs.

### Use cases
- Video dubbing, audiobook generation, private transcription.
- Giving AI agents local TTS/STT via MCP.

### Resources
- https://lnkd.in/ee-UK6Mk

---

## 13. RustXNG: self-hosted web search + scraping for agents

**Source:** Charly Wargnier — [post](https://www.linkedin.com/feed/update/urn:li:activity:7538185293242441728/)

### Overview
A single Rust binary that gives AI agents self-hosted web search and scraping over HTTP and MCP.

### Details
- Merges results from many search providers into one ranked list.
- Fetches pages and extracts Markdown, links and records.
- Read-only MCP tools: `search`, `read_page`, `scrape_page`.
- Optional local index of chosen sites.
- Loopback by default, no phone-home, respects robots.txt. Free and open source.

### Use cases
- Private, self-hosted web search tool for agents (no third-party search API).

### Resources
- Repo link was in the post's first comment.

---

## 14. NVIDIA Auto Ontology: semantic layer for text-to-SQL agents

**Source:** Soham Mehta — [post](https://www.linkedin.com/feed/update/urn:li:activity:7532232661025652736/)

### Overview
NVIDIA open-sourced *Auto Ontology* (15K+ stars, Apache-2.0), which builds a semantic knowledge graph from enterprise database metadata so agents understand what the data *means*.

### Details
- Problem: "What was our revenue last quarter?" Hundreds of tables, several revenue definitions, complex joins and cryptic columns mean an LLM can write valid SQL that returns the wrong number.
- The graph connects: business concepts → tables/columns; relationships and valid join paths; metrics → reusable SQL; definitions, synonyms, lineage; human-reviewed definitions.
- The agent retrieves business context before generating SQL, and can return the query and execution steps for inspection.
- Exposed via **MCP, CLI and API** so multiple agents share the same definitions.

### Use cases
- Reliable text-to-SQL / analytics agents over large enterprise warehouses.
- A shared semantic layer for multiple data agents.

---

## 15. NVIDIA Molt: single-file RL framework

**Source:** Avi Chawla — [post](https://www.linkedin.com/feed/update/urn:li:activity:7525551326420905984/)

### Overview
In NVIDIA's *Molt*, your whole RL setup is one Python file: write a class with a `step()` that returns a reward, and the framework handles everything up to 1T-class MoE training.

### Details
- Traditional RL frameworks need env/reward code inside the trainer and a separately trained reward model with its own GPUs. Molt drops both.
- Each run takes an `agent_path` flag pointing to one module; trainer code never changes.
- Two plug-in options:
  - **`Env` class:** `step()` receives model output and returns a reward; the framework handles model calls, tokenization and multi-turn looping.
  - **`ChatAgent` class:** bring your own agent loop using a standard OpenAI/Anthropic client; Molt spins up a local server so calls hit its vLLM engines.
- Rewards: string-match grader, sandboxed code execution, or LLM-as-judge.
- Under the hood: one trainable actor (+ optional PPO critic) on FSDP2, vLLM for rollouts, Ray queues so generation, training and weight sync overlap.
- Scale by flags: the same script trains 8B on one node or DeepSeek-V3-scale MoE on a cluster.

### Use cases
- RL fine-tuning of existing agents with programmatic or LLM-judge rewards.

### Resources
- Repo: https://lnkd.in/d49aGS7i

---

## 16. NVIDIA NVKE & NVKR: Kubernetes for GPU/AI workloads

**Source:** Hyder Abbas — [post](https://www.linkedin.com/feed/update/urn:li:activity:7526303759061213184/)

### Overview
NVIDIA announced two open-source projects, **NVKE (NVIDIA Kubernetes Engine)** and **NVKR (NVIDIA Kubernetes Recipes)**, for provisioning, orchestrating, monitoring and scaling GPU resources.

### Details
- AI workloads need infrastructure as well as GPUs, and Kubernetes is becoming central to that.
- AI engineering adds demand for cloud/DevOps skills rather than replacing them.
- Calling an LLM API is useful; knowing how AI systems run and scale in production is where the engineering depth is.

### Use cases
- GPU cluster orchestration for enterprise AI platforms.

---

## 17. Self-hosting Qwen 4 (35B-A3B) on one GPU with vLLM

**Source:** Nurul Wahida Md Jasman — [post](https://www.linkedin.com/feed/update/urn:li:activity:7536325580636631040/)

### Overview
A practical report on self-hosting Qwen 4 (Qwen4-35B-A3B, FP8) on one workstation GPU with vLLM in Docker for analytics work.

### Details
- **Flow:**
  1. Prepare: check GPU, RAM and disk headroom, and whether the model (56 GB) is already downloaded.
  2. Deploy: start the vLLM container on its own GPU/port; smoke-test with thinking mode on and off.
  3. Evaluate: speed benchmark, quality test on real tasks, write-up, then shut down to free the shared GPU.
- **Results:** ~0.1 s to first token; ~69 tok/s single user; ~301 tok/s total with 8 concurrent users; 4.5/5 average across 5 tasks (SQL, dbt, business summary, Python data cleaning, hallucination check).
- **Lessons:**
  - A 35B MoE with ~3B active params is fast enough for a small team on one GPU.
  - Good SQL/dbt fixes but still needs review (it invented one "example output").
  - Specific prompts matter a lot.
  - It admitted unknown company facts instead of making them up.
  - Next value step: connect to internal data (RAG / text-to-SQL).

### Use cases
- On-prem LLM for data/analytics teams; a template for evaluating local models.

---

## 18. Apple Mac as AI inference infrastructure

**Source:** Bary Huang — [post](https://www.linkedin.com/feed/update/urn:li:activity:7533729787614363648/)

### Overview
A production report: a Mac mini running transcription and speaker diarization replaced cloud transcription services on both speed and cost.

### Details
- Mac mini: ~15× real time at ~1/22 the cost of AssemblyAI and ~1/34 of OpenAI Whisper (API).
- ~2× faster than an NVIDIA Jetson Orin Nano Super on the same models.
- Memory size and native APIs matter; **Metal is to Mac what CUDA is to NVIDIA**.
- Native C reimplementations of Qwen3-ASR and Community-1 diarization (Metal on Mac, CUDA on Jetson).
- Batches speech segments so the decoder reuses weights across segments.
- Next idea: a private cluster of Macs for AI workloads.

### Use cases
- Low-cost on-prem transcription/diarization; edge AI inference.

---

## 19. Post-quantum cryptography migration

**Source:** Miguel Fierro — [post](https://www.linkedin.com/feed/update/urn:li:activity:7534149045200683008/)

### Overview
A call to start migrating to post-quantum cryptography (PQC). Per the post, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, Oracle and SpaceX urged the move, and Cloudflare's CEO called it urgent.

### Details
- **Depends on RSA/elliptic curves today:** HTTPS, SSH and VPNs, software updates, Bitcoin/Ethereum wallets.
- **Changes in a typical stack:**
  - Git SSH: `curve25519` key exchange → hybrid `mlkem768x25519`.
  - API keys: sent over PQ-hybrid TLS, kept in a secret manager, easy to rotate.
  - Signed tokens: RS256/ES256 → ML-DSA or a crypto-agile signing layer.
- **Suggested agent prompt:** scan all codebases for RSA, ECDSA and curve25519 usage; propose a plan to switch to hybrid PQ (mlkem768x25519 for SSH, PQ-hybrid TLS, ML-DSA for tokens); show the plan before changing anything.

### Use cases
- Crypto inventory and PQC migration planning across codebases (agent-assisted).

---

## 20. Claude Certified Architect: free prep roadmap

**Source:** Luís Rodrigues — [post](https://www.linkedin.com/feed/update/urn:li:activity:7526622350633558016/)

### Overview
A step-by-step plan to prepare for the Claude Certified Architect exam using Anthropic's free training.

### Details
1. **Anthropic Academy**: free courses on the API, Claude Code, MCP and agentic workflows. https://lnkd.in/eCCT4YK6
2. **Core tech docs**: MCP https://lnkd.in/eMFTyPvG · Skills https://lnkd.in/eBbe592U · API https://lnkd.in/eddEAUs9
3. **Official exam guide**: blueprint, domains, sample questions. https://lnkd.in/e56V_TeQ
4. **Unofficial mock exam** to find weak areas. https://lnkd.in/eRa_8Phh
5. **Free registration** if your company isn't a Claude partner. https://lnkd.in/em9nvPrN
6. **Book the exam** through Anthropic. https://lnkd.in/eSdiGNV4
- Certification is the start; build real use cases afterwards.
