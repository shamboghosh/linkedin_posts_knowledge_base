# LinkedIn Knowledge Base — Part 4: Agent Protocols, Skills, Evals & Engineering Case Studies

> Source: Shambo Ghosh's LinkedIn saved posts (knowledge posts only). Captured 27 Dec 2026.
> 18 posts in this file. Short links (lnkd.in) are kept as they appeared in the post. Facts marked "README" come from the linked GitHub repo, not the post.

## Contents
1. [Database and infrastructure scaling: 10 case studies to study](#1-database-and-infrastructure-scaling-10-case-studies-to-study)
2. [10 free engineering blogs that teach production AI](#2-10-free-engineering-blogs-that-teach-production-ai)
3. [ai-engineering-from-scratch: free AI engineer path](#3-ai-engineering-from-scratch-free-ai-engineer-path)
4. [LLM evals playlist by CampusX](#4-llm-evals-playlist-by-campusx)
5. [Agent traces: raven-1 and agent-strace](#5-agent-traces-raven-1-and-agent-strace)
6. [AG-UI 1.0: open protocol between agents and apps](#6-ag-ui-10-open-protocol-between-agents-and-apps)
7. [AG-UI adoption: 100 million downloads](#7-ag-ui-adoption-100-million-downloads)
8. [Agensh: 1,024 coding agents without an orchestrator](#8-agensh-1024-coding-agents-without-an-orchestrator)
9. [DeepSeek Harness: bring your own model](#9-deepseek-harness-bring-your-own-model)
10. [AWS AI-DLC: staged workflow for coding agents](#10-aws-ai-dlc-staged-workflow-for-coding-agents)
11. [everything-claude-code (ECC): full Claude Code setup](#11-everything-claude-code-ecc-full-claude-code-setup)
12. [claude-code-best-practice: guide by feature](#12-claude-code-best-practice-guide-by-feature)
13. [anthropics/skills: Anthropic's official skills repo](#13-anthropicsskills-anthropics-official-skills-repo)
14. [find-skills: search engine for agent skills](#14-find-skills-search-engine-for-agent-skills)
15. [10 GitHub repos for Claude users](#15-10-github-repos-for-claude-users)
16. [OpenTick: trading terminal written in Rattle](#16-opentick-trading-terminal-written-in-rattle)
17. [MIT + NO CLAUDE: a license that bans one company](#17-mit--no-claude-a-license-that-bans-one-company)
18. [OpenWorks: OpenAI's local AI partner program](#18-openworks-openais-local-ai-partner-program)

---

## 1. Database and infrastructure scaling: 10 case studies to study

**Source:** Dimitri Tarasowski — [post](https://www.linkedin.com/feed/update/urn:li:activity:7542620301445111808/)

### Overview
A reading list of ten real scaling stories, with a method for turning each one into a decision you can apply to your own system.

### Details
| # | Case study | What to look for |
|---|------------|------------------|
| 1 | OpenAI: Postgres scaling | What ~50 read replicas took off the primary, and which queries could still overload it |
| 2 | Figma: Postgres sharding | Splitting data logically before moving it to separate machines; the order of operations |
| 3 | Slack: Vitess migration | Moving MySQL workloads to shards without every app team migrating at once |
| 4 | Shopify: Rails backend for Shop | Where the shard key shows up in code, and what happens to cross-shard queries |
| 5 | Discord: message storage | How one busy channel overloads a partition, and what changed between app and database |
| 6 | Discord: message search | Why the search index needed its own scaling plan |
| 7 | Stripe: online migrations | Dual writes, backfills, read cutovers, and what to check at each step |
| 8 | Spotify: event pipelines | Separate streams per event type, so a busy one scales independently |
| 9 | GitHub: MySQL 8 upgrade | Making a major upgrade repeatable across a fleet |
| 10 | ChatGPT: global storage | Where a cache saved a cross-region round trip, and how much stale data was acceptable |

**How to read them:** one per week. After each, write four lines:
1. What saturated first
2. How they measured it
3. What they changed
4. What got harder afterwards

Then pick a system you own and name the number that would make you take the same decision.

### Use cases
- System design interview preparation using real trade-offs.
- Deciding when replicas, sharding or caching are justified for your own system.

---

## 2. 10 free engineering blogs that teach production AI

**Source:** Sameer Bhardwaj — [post](https://www.linkedin.com/feed/update/urn:li:activity:7538940528122511362/)

### Overview
Most AI courses teach you to build a RAG app, but few teach you to tell whether a change made it better. These engineering blogs explain what teams tried, what failed and why they settled on an approach.

### Details
- Example of the problem: raising chunk size from 500 to 1,000 tokens fixes one answer. What happened to the other 200 questions that were already correct?

| # | Company | Topic | Link |
|---|---------|-------|------|
| 1 | Intercom | Testing its AI agent before changes reach customers | https://www.intercom.com/changes/en/162626-fin-evals-test-every-change-to-fin-before-it-reaches-customers |
| 2 | Slack | Permissions in AI search | https://slack.engineering/how-we-built-enterprise-search-to-be-secure-and-private/ |
| 3 | Vercel | Why it removed 80% of its agent's tools | https://vercel.com/blog/we-removed-80-percent-of-our-agents-tools |
| 4 | Cursor | Applying code changes quickly | https://cursor.com/blog/instant-apply |
| 5 | Duolingo | Remembering past conversations | https://blog.duolingo.com/ai-and-video-call/ |
| 6 | OpenAI | Detecting when a user has finished speaking | https://developers.openai.com/api/docs/guides/realtime-vad |
| 7 | Anthropic | Why Claude was made to use absolute file paths | https://www.anthropic.com/research/swe-bench-sonnet |
| 8 | Shopify | Managing context for AI agents | https://shopify.engineering/building-production-ready-agentic-systems |
| 9 | Netflix | Finding specific scenes in hours of footage | https://netflixtechblog.com/powering-multimodal-intelligence-for-video-search-3e0020cf1202 |
| 10 | Cloudflare | Cutting AI code review costs by 68% | https://blog.cloudflare.com/obsessive-inference-optimization |

### Use cases
- Learning regression testing, access control and cost control for production agents.

---

## 3. ai-engineering-from-scratch: free AI engineer path

**Source:** Ved Prakash Meena — [post](https://www.linkedin.com/feed/update/urn:li:activity:7542195469238788096/)

### Overview
A free, MIT-licensed GitHub course (84K+ stars) covering the path from math and ML basics to agents and production, in 20 phases.

### Details
- Size: 528 lessons in the post; the README now lists 542, in Python, TypeScript, Rust, Julia and Go.
- Method (README): build the small version yourself first, then see where production tools do the same work.
- Direct links from the post:
  1. LLMs from scratch (tokenizer, transformer, training) — https://lnkd.in/gjaw2pWT
  2. RAG, fine-tuning and evals — https://lnkd.in/gT_i_u6q
  3. MCP, tool calling and protocols — https://lnkd.in/gsuMYz8r
  4. Agents and agent engineering — https://lnkd.in/ggWCr5yg
  5. Infrastructure and production — https://lnkd.in/gNeMePMi
  6. Project: terminal coding agent — https://lnkd.in/gECBJVYF
  7. Project: production RAG chatbot — https://lnkd.in/g7u8xfVn
- Where to start (README estimates):

| Background | Start at | Time |
|------------|----------|------|
| New to programming and AI | Phase 0: Setup | ~306 hours |
| Know Python, new to ML | Phase 1: Math foundations | ~270 hours |
| Know ML, new to deep learning | Phase 3: Deep learning core | ~200 hours |
| Know deep learning, want LLMs and agents | Phase 10: LLMs from scratch | ~100 hours |
| Senior engineer, agents only | Phase 14: Agent engineering | ~60 hours |

### Use cases
- A structured self-study plan with an entry point that matches your background.
- Using a coding agent as a tutor: `npx skills add rohitg00/ai-engineering-from-scratch` (README).

### Resources
- Repo: https://lnkd.in/d9NmEd5Y (GitHub: `rohitg00/ai-engineering-from-scratch`)
- Website link from the post: https://lnkd.in/gxKszH7Q

---

## 4. LLM evals playlist by CampusX

**Source:** Karan Lakhani — [post](https://www.linkedin.com/feed/update/urn:li:activity:7542117017143853056/)

### Overview
A free 18-video YouTube playlist (145K+ views) on evaluating LLM applications, from concepts to testing.

### Details
- Topics covered:
  1. Model evals vs app evals
  2. LLM-as-a-judge vs reference-based evals
  3. Offline vs online evals
  4. Evaluating a full RAG pipeline
  5. Why G-Eval works as an LLM judge
  6. Monitoring production RAG with LangSmith
- Where to start: Lesson 1 if new to evals, Lesson 12 if building RAG apps, Lesson 11 for GenAI interviews.

### Use cases
- Adding evaluation to an existing RAG app.
- GenAI interview preparation.

### Resources
- Playlist (as posted in the comments): https://www.youtube.com/playlist?list=PLEneLIDJFpcA

---

## 5. Agent traces: raven-1 and agent-strace

**Source:** Cobus Greyling — [post](https://www.linkedin.com/feed/update/urn:li:activity:7540387456332754944/)

### Overview
As agents run on their own for longer, the trace becomes the only record of what they tried, what failed and what they proved. The post compares a cloud approach (LangChain's "agent lake" and raven-1) with a lightweight local tool (agent-strace).

### Details
- **Agent lake:** LangChain's term for a dedicated store of agent traces, paired with compute to query and learn from them.
- **raven-1:** a LangChain model built only to evaluate agent traces, up to 5 million tokens long, pointing to the exact evidence behind its answer.
  - It returns typed answers plus evidence and is hosted only: the weights are not public (from the author's guide repo).
- **agent-strace:** uses coding-agent hooks (Claude Code, Codex, Copilot, Cursor, Gemini CLI, OpenCode) to save each session as local files with secrets redacted. Three commands read the recording before a PR merges:
  - `review`: posts what the session proved and missed, including traps such as a test run that executed zero tests and still exited clean.
  - `share`: packs the timeline into one local HTML file, with prompts and tool values left out by default.
  - `cognitive-debt`: tracks how many agent-written lines merged without a real human review.
- The project is called `agent-trace` but the command is `agent-strace`. Its README labels it experimental and says not to treat it as a production security boundary.
- Takeaway: don't trust agent output on its own; inspect the trace.

### Use cases
- Checking an agent's pull request before merging, locally or as a GitHub Action.
- Measuring how much AI-written code ships without review.

### Resources
- agent-trace repo: https://github.com/Siddhant-K-code/agent-trace
- PR walkthrough: https://siddhantkhare.com/writing/what-to-check-before-you-merge-an-agent-pull-request
- LangChain raven-1 blog: https://www.langchain.com/blog/raven-1-evaluating-agent-trajectories
- Author's raven-1 guide: https://github.com/cobusgreyling/raven-1

---

## 6. AG-UI 1.0: open protocol between agents and apps

**Source:** Charly Wargnier — [post](https://www.linkedin.com/feed/update/urn:li:activity:7541148021934297088/)

### Overview
AG-UI is a free, open-source protocol (23.7k stars) that replaces custom agent-to-frontend wiring with one event stream. Version 1.0 has a frozen spec.

### Details
- The agent emits typed events and any client can render them.
- It streams tokens, tool calls, shared state and pauses for human input.
- The same agent can power a web app, mobile app, terminal or Slack.
- The 1.0 spec is backed by a JSON Schema, and the TypeScript, Python and .NET SDKs are generated from it.
- 0.x agents work with 1.0 clients and the reverse (README).
- How it fits with other protocols (README):

| Protocol | Connects |
|----------|----------|
| MCP | Agent to tools and data |
| A2A | Agent to other agents |
| AG-UI | Agent to users and apps |

### Use cases
- Adding a chat or approval UI to an existing agent without writing custom streaming code.
- Serving one agent on several front ends.
- Quick start: `npx create-ag-ui-app@latest`

### Resources
- Repo: https://github.com/ag-ui-protocol/ag-ui

---

## 7. AG-UI adoption: 100 million downloads

**Source:** Atai Barkai (CEO, CopilotKit) — [post](https://www.linkedin.com/feed/update/urn:li:activity:7539404087600128000/)

### Overview
AG-UI passed 100 million downloads. The author, whose company builds on it, credits adoption across the agent ecosystem.

### Details
- Weekly installs grew about 90x from roughly 150K a week a little over a year ago.
- Microsoft, Google, AWS, Oracle, LangChain, CrewAI, Mastra, Pydantic AI and others now support it, so an agent built on most frameworks can plug into any front end.
- **OpenBot**, the company's AI workspace, is built on AG-UI. It runs personal bots with any model or agent on mobile, desktop and web, and is free for personal use.

### Use cases
- Choosing an agent UI layer that isn't tied to one framework.

### Resources
- AG-UI on GitHub: https://lnkd.in/dm4-ZMjb
- OpenBot: https://open.bot

---

## 8. Agensh: 1,024 coding agents without an orchestrator

**Source:** Artem Kukharenko — [post](https://www.linkedin.com/feed/update/urn:li:activity:7541127616569720832/)

### Overview
Microsoft open-sourced *Agensh*, a harness that coordinates up to 1,024 AI coding agents with no central orchestrator.

### Details
- Each agent picks a sub-task, does it, checks the result and merges it through a pull request in Gitea, like an engineer on a team. Agents message each other through Mattermost (README).
- Tested on the 5 hardest ProgramBench tasks, where agents rebuild a real program such as Pandoc. They can run the original binary but can't inspect its contents.
- **Same agent-hours:** 16 agents for 6 hours vs 1 agent for 96 hours. The team had higher average pass rates and reached comparable results at lower token cost.
- **Scaling on Pandoc, 6 hours each:** 1 agent passed 34% of tests; 1,024 agents passed 55%. The README shows 128 agents already at about 51%, so gains flatten at large team sizes.
- Some agents became integrators on their own, and others handed them code to merge.
- Works with Claude Code, Codex, Copilot CLI and Pi. MIT licensed.

### Use cases
- Large, divisible coding work such as rewrites, ports and migrations.
- Studying how agent teams coordinate through ordinary Git and chat tools.

### Resources
- Repo: https://lnkd.in/e-NQzkAA (GitHub: `microsoft/agensh`)
- Paper: https://arxiv.org/abs/2609.26781

---

## 9. DeepSeek Harness: bring your own model

**Source:** Anthony Hanson-Harrison — [post](https://www.linkedin.com/feed/update/urn:li:activity:7539373931225452544/)

### Overview
DeepSeek Harness is an MIT-licensed coding-agent harness that lets you choose the model behind it. The post reports 74,000 stars in one day and 295.6k after four months.

### Details
- Analogy: the harness is the car and the inference server is the engine.
- Supported engines, using your own API key: DeepSeek, Claude, OpenAI or Codex, Qwen, Kimi, GLM, or a model you host.
- You can switch models in settings and the next request uses the new one, with no restart.
- Everything is a plugin, so anyone can extend it.
- **Catches:**
  - Free to install, not free to run: you pay for a subscription, API tokens or your own hardware.
  - It is a developer preview with breaking changes expected.
  - Its safety notice says it has had no security audit and can modify or delete files. DeepSeek recommends a disposable VM or container.
- Run it (README): `npx @deepseek-ai/dsh web`, which opens a local web UI on port 3080.

### Use cases
- Avoiding lock-in to one AI vendor for coding agents.
- Comparing models on the same task inside one harness.

### Resources
- Repo (README): https://github.com/deepseek-ai/deepseek-harness

---

## 10. AWS AI-DLC: staged workflow for coding agents

**Source:** Michał Krzyżanowski — [post](https://www.linkedin.com/feed/update/urn:li:activity:7541555788524388352/)

### Overview
AI-DLC (AI-Driven Development Life Cycle) is a free, open-source AWS workflow. The agent works stage by stage and waits for your approval before moving on, instead of improvising across the codebase.

### Details
- The number of stages depends on the work: a bug fix takes 6, regulated work takes 30.
- Works in Claude Code, Kiro, Codex, Cursor, opencode and GitHub Copilot.
- 11 profiles, including bugfix, refactor, security patch, infrastructure and enterprise.
- Requirements, plans and approvals are saved as files in the project.
- Corrections you choose to keep become rules for the next run.
- A CI check can flag code changed after review.
- MIT-0 license.
- The full lifecycle has 5 phases, 33 stages and 14 agents (README).
- **Limit:** the audit trail records your git name, which isn't proof of identity. Keep your PR approvals.

### Use cases
- Start small with a real bug: `/aidlc bugfix <describe the bug>`
- Teams that need traceable requirements, approvals and review evidence for AI-written code.

### Resources
- Repo: https://lnkd.in/dfXxdRKw (GitHub: `awslabs/aidlc-workflows`)

---

## 11. everything-claude-code (ECC): full Claude Code setup

**Source:** Sarthak Rastogi — [post](https://www.linkedin.com/feed/update/urn:li:activity:7542371102497374209/)

### Overview
An Anthropic hackathon winner open-sourced his whole Claude Code setup (117k+ stars): agents, skills, commands, rules and hooks that work together.

### Details
- **Agents:** planner, architect, code reviewer, security auditor, build-error resolvers (Python, Java, Go, Rust, C++), E2E runners, refactor cleaners, doc updaters.
- **Skills:** TDD, eval harnesses, verification loops, token optimization, cost-aware LLM pipelines, and turning sessions into reusable skills.
- **Commands:** `/plan` (break down features), `/tdd` (test-first), `/verify` (evaluation loops), `/multi-*` (multi-agent workflows), `/pm2` (manage services).
- **Rules:** always-on coding standards, testing requirements and security checks, by language.
- **Hooks:** save and load memory across sessions, evaluate outputs, suggest compaction before context runs out.
- **System layer:** context modes (dev, review, research), MCP integrations, cross-platform installers and a test suite.
- **Examples:** Next.js + Stripe SaaS, Django APIs, Go microservices, Rust backends.
- The post counts 100+ skills and 60+ commands. The README now lists 72 agents, 329 skills and 99 legacy commands.

### Use cases
- A ready-made plan → test → implement → review → verify process for Claude Code.
- A reference for structuring your own agents, rules and hooks.

### Resources
- The post didn't link the repo. It matches `affaan-m/everything-claude-code`, now called ECC: https://github.com/affaan-m/ECC
- The README warns that unofficial copies may contain malware, so install only from the official repo.
- Author's newsletter: https://lnkd.in/ehxEYRJY

---

## 12. claude-code-best-practice: guide by feature

**Source:** Ved Prakash Meena — [post](https://www.linkedin.com/feed/update/urn:li:activity:7539980970448486400/)

### Overview
A GitHub guide (73K+ stars) to getting more out of Claude Code, organized by feature. It appears to be the same repo as topic 6 in Part 1; this post adds direct links to each section.

### Details
1. Agents — https://lnkd.in/gTAKUTTf
2. Commands (reusable prompts) — https://lnkd.in/g2zRAyG7
3. Ready-to-use skills — https://lnkd.in/g-DDFS5f
4. Memory with `CLAUDE.md` and rules — https://lnkd.in/gWNMqxHB
5. MCP servers for outside tools — https://lnkd.in/gkHWwDnA
6. Workflows (command → agent → skill) — https://lnkd.in/gbeB4pEU

### Use cases
- Looking up one Claude Code feature with a working example.

### Resources
- Repo: https://lnkd.in/gbJWtNB7 (GitHub: `shanraisshan/claude-code-best-practice`)

---

## 13. anthropics/skills: Anthropic's official skills repo

**Source:** Ved Prakash Meena — [post](https://www.linkedin.com/feed/update/urn:li:activity:7539663126355410944/)

### Overview
Anthropic's public skills repo (209K+ stars): folders of instructions, scripts and resources that Claude loads for specialized tasks.

### Details
1. MCP builder (best practices for MCP servers) — https://lnkd.in/gub_scyn
2. Claude API — https://lnkd.in/gCdZjQ83
3. Prompt caching — https://lnkd.in/ghMc8Vzk
4. Agent design patterns — https://lnkd.in/ggiAXTRa
5. Skill creator (test and improve skills) — https://lnkd.in/ghXrXXjb
- From the README:
  - It includes the Word, PDF, PowerPoint and Excel skills that power Claude's document features.
  - A basic skill is a folder with a `SKILL.md` file; only `name` and `description` are required.
  - The skills are for demonstration and education, so test them before relying on them.

### Use cases
- A template for writing your own skills.
- Install in Claude Code: `/plugin marketplace add anthropics/skills`

### Resources
- Repo: https://lnkd.in/gzG7n7MZ (GitHub: `anthropics/skills`)

---

## 14. find-skills: search engine for agent skills

**Source:** Akshay Pachaar — [post](https://www.linkedin.com/feed/update/urn:li:activity:7541508383783440384/)

### Overview
*find-skills* is a free, open-source skill from Vercel that lets Claude search a directory of 700k+ skills and install one with your approval. The post reports 4.9M installs.

### Details
- Install: `npx skills add vercel-labs/skills --skill find-skills`
- Then ask, for example, "find a skill for PR reviews". Claude:
  1. Works out the task you need help with
  2. Checks the most popular skills on skills.sh first
  3. Searches the full directory if none fit
  4. Checks security audits, installs, GitHub stars and source
  5. Shows the best matches and installs one only if you approve
- If nothing fits, it offers to do the task directly.
- Anyone can publish a skill and some have been malicious, so step 4 matters most. The skill's own instructions advise caution with anything under 100 installs.
- Also works with Codex and Cursor.

### Use cases
- Finding a vetted skill without browsing directories by hand.
- Pairs well with a scanner such as SkillSpector (Part 1, topic 14).

### Resources
- https://skills.sh/vercel-labs/skills/find-skills

---

## 15. 10 GitHub repos for Claude users

**Source:** Gowtham SB — [post](https://www.linkedin.com/feed/update/urn:li:activity:7541696183191367681/)

### Overview
Ten free repos that extend Claude. The author checked that every link worked on the day of posting.

### Details
| # | Repo | What it does | Stars | Link |
|---|------|--------------|-------|------|
| 1 | Superpowers | Skills framework: Claude plans and reviews its own work | 342k | https://lnkd.in/gpuQkYkc |
| 2 | Anthropic Skills | Official skills from Anthropic | 211k | https://lnkd.in/gP3wtfjR |
| 3 | Claude Code | Official agentic coding tool | 160k | https://lnkd.in/gHpJmiTf |
| 4 | Claude Mem | Remembers previous sessions | 123k | https://lnkd.in/gKrPJp2t |
| 5 | Awesome Claude Skills | Curated skills collection | 82k | https://lnkd.in/gjfEJQXa |
| 6 | Context7 | Up-to-date docs, so Claude doesn't guess APIs | 66k | https://lnkd.in/gu25iSsg |
| 7 | Awesome Claude Code | Claude Code resources in one place | 60k | https://lnkd.in/geZcESkW |
| 8 | Claude Cookbooks | Official notebooks for learning by building | 56k | https://lnkd.in/gcG_McSY |
| 9 | Claude Plugins Official | Anthropic's plugin directory | 50k | https://lnkd.in/g75CHWqm |
| 10 | Agents | Plugins, agents and skills for software teams | 44k | https://lnkd.in/gTUNQmeP |

- Warning from the post: stars show popularity, not safety. Read any repo before you install it.

---

## 16. OpenTick: trading terminal written in Rattle

**Source:** Usman Yousaf — [post](https://www.linkedin.com/feed/update/urn:li:activity:7540491049706659840/)

### Overview
OpenTick is an open-source, self-hosted alternative to TradingView. It is written in Rattle, Anthropic's Rust-like open-source language designed so code can be mathematically proved correct.

### Details
- 8 chart timeframes, 8 technical indicators, 11 drawing tools.
- Real-time price alerts, historical bar replay, depth of market and paper trading.
- The whole chart UI is about 120 KB (the README now says 130 KB), with no runtime dependencies.
- Speed: the post cites the developer's report of roughly 10x faster debug builds than Rust. This is the author's own measurement on one machine.
- The live demo uses real Binance prices. The native binary uses generated data unless you connect an exchange yourself (README).

### Use cases
- A compact example of a real application written in Rattle.
- Practising with charts and paper trading offline.

### Resources
- Repo: https://lnkd.in/dFYnSsBT (GitHub: `RitOnchain/opentick`)

---

## 17. MIT + NO CLAUDE: a license that bans one company

**Source:** Dev Patel — [post](https://www.linkedin.com/feed/update/urn:li:activity:7540338673683333120/)

### Overview
A new software license, "MIT + NO CLAUDE", gives code away freely to everyone except Anthropic. The post reports 1,500 GitHub stars in 10 hours and projects already switching.

### Details
As described in the post (the license text itself wasn't linked):
- The ban carries over: if you build on the code, Anthropic can't use your product either. It extends to trained model weights.
- A license that singles out one company doesn't meet the definition of open source, so adopters give up that label.
- Projects said to have switched include `llm.asm` (9,000 stars) and a 1,500-star agent framework built for Claude Code.
- The author's view is that one major Python library switching could affect the whole supply chain. Some commenters disagreed and warned it could push companies to build in-house and hurt shared libraries.

### Use cases
- A reminder to check dependency licenses, including nested ones, before upgrading.

---

## 18. OpenWorks: OpenAI's local AI partner program

**Source:** Shyam Sundar Nagarajan — [post](https://www.linkedin.com/feed/update/urn:li:activity:7539170850982334464/)

### Overview
OpenWorks is an OpenAI program that pays local partners to help neighbourhood businesses adopt AI. The post says up to $8,000 a month.

### Details
- Partners work directly with restaurants, retailers, manufacturers and family-run businesses.
- Typical help: finding customers, marketing campaigns, automating admin work, managing inventory and building simple tools.
- Commitment: at least four days a month with local businesses, plus a monthly community workshop.
- OpenAI provides resources, tools and support.
- The pilot covers 20 communities in the US. No India rollout had been announced when the post was written.

### Use cases
- A model for offering AI adoption services to small businesses.

### Resources
- https://lnkd.in/gWc34ziz (https://openai.com/openworks/)
