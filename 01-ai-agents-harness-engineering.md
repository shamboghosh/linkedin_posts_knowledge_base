# LinkedIn Knowledge Base — Part 1: AI Agents, Harness Engineering & Agent Tooling

> Source: Shambo Ghosh's LinkedIn saved posts (knowledge posts only). Captured 18 Dec 2026.
> 20 posts in this file. Short links (lnkd.in) are kept as they appeared in the post.

## Contents
1. [Event-Driven Agentic Architecture (O'Reilly book)](#1-event-driven-agentic-architecture-oreilly-book)
2. [Harness Engineering: the new core AI skill](#2-harness-engineering-the-new-core-ai-skill)
3. [AI Harness Design crash course (Google Advent of Agents)](#3-ai-harness-design-crash-course-google-advent-of-agents)
4. [Google Harness²: recursive agent harnessing](#4-google-harness-recursive-agent-harnessing)
5. [Decode: build a Claude Code-style coding agent from scratch](#5-decode-build-a-claude-code-style-coding-agent-from-scratch)
6. [Claude Code best-practices repository](#6-claude-code-best-practices-repository)
7. [10 free videos to master Claude Code](#7-10-free-videos-to-master-claude-code)
8. [Spotify cut Claude Code token spend by 90% with model routing](#8-spotify-cut-claude-code-token-spend-by-90-with-model-routing)
9. [Amazon: tiny decision models for agent choices (98% cost cut)](#9-amazon-tiny-decision-models-for-agent-choices-98-cost-cut)
10. [Fine-tune an LLM into a decision model with Unsloth](#10-fine-tune-an-llm-into-a-decision-model-with-unsloth)
11. [Uber: treating agent skills as production software](#11-uber-treating-agent-skills-as-production-software)
12. [Uber: how to evaluate 5,000 agent skills](#12-uber-how-to-evaluate-5000-agent-skills)
13. [Open-source AI configs/skills from big tech teams](#13-open-source-ai-configsskills-from-big-tech-teams)
14. [SkillSpector: NVIDIA's security scanner for agent skills](#14-skillspector-nvidias-security-scanner-for-agent-skills)
15. [/last30days: multi-source research skill](#15-last30days-multi-source-research-skill)
16. [sleepytoken: use leftover agent quota overnight](#16-sleepytoken-use-leftover-agent-quota-overnight)
17. [Google ADK for Java + Spring AI](#17-google-adk-for-java--spring-ai)
18. [OpenLIT: OpenTelemetry tracing for agents](#18-openlit-opentelemetry-tracing-for-agents)
19. [SuperGrep: context-aware agentic code review](#19-supergrep-context-aware-agentic-code-review)
20. [Meko: context engine for agentic AI](#20-meko-context-engine-for-agentic-ai)

---

## 1. Event-Driven Agentic Architecture (O'Reilly book)

**Source:** Milen Kovachev (Tech Lead, Google Cloud) — [post](https://www.linkedin.com/feed/update/urn:li:activity:7539324811408388096/)

### Overview
An Early Release O'Reilly book on combining event-driven architecture with autonomous AI agents to build reliable, production-grade multi-agent systems.

### Details
- **Problem:** Most multi-agent prototypes use synchronous, point-to-point calls. In production, unpredictable LLM latency, process restarts and multi-day human approvals turn these into lost work and cascading failures.
- **Topics covered:** decoupled event routing, stateless context management, long-running sagas, human-in-the-loop approvals, semantic rollbacks, cost controls and observability.
- Framework-, broker- and cloud-agnostic. Every pattern is shown in working code while building one enterprise application chapter by chapter.
- **Ch. 1–2 (live):** why synchronous agent calls break down, when event-driven decoupling is worth it, domain boundaries, event data contracts, the *agent activator* pattern, correlation tracking.
- **Ch. 3 (coming):** durable business state and idempotency for multi-turn workflows.

### Use cases
- Enterprise workflows where agents must survive restarts, wait days for approvals, or be rolled back.
- Moving a synchronous multi-agent prototype onto Kafka-style event infrastructure.

### Resources
- Read on O'Reilly: https://lnkd.in/gaDkWaf8
- Companion code: https://lnkd.in/gGtY7KWE

---

## 2. Harness Engineering: the new core AI skill

**Source:** Hossein Hashemi (Lead AI FDE, BCG) — [post](https://www.linkedin.com/feed/update/urn:li:activity:7538663197524783104/)

### Overview
A *harness* is everything around the model: what it reads first, what it remembers between sessions, and how it proves the work is actually done. The post argues that harness design, not prompting, separates demos from production.

### Details
- Anthropic's experiment: same model (Claude Opus 4.5), same prompt ("build a 2D retro game maker").
  - Model alone: ~$9, 20 min → broken game.
  - Model + harness: ~$200, 6 hours → a playable game.
- The model didn't change; the harness did. Prompts say *what* to do, harnesses make sure it *gets done*.
- Free resource: **Learn Harness Engineering**
  - 14 lectures + 8 hands-on projects, all building one real app.
  - Copy-ready templates: `AGENTS.md`, `feature_list.json`, `init.sh`.
  - How Claude Code, Codex and others build their harnesses.
  - MIT licensed, 16 languages, 27k+ stars.

### Use cases
- FDE / client work: turning an AI demo into something a client can trust "on Monday morning".
- Long-running coding agents that need persistent progress tracking and verification.

### Resources
- "Learn Harness Engineering" (link was in the post's comments)

---

## 3. AI Harness Design crash course (Google Advent of Agents)

**Source:** Qingyue (Annie) Wang — [post](https://www.linkedin.com/feed/update/urn:li:activity:7534770010834219008/)

### Overview
A crash course on AI harness design featured in Google's *Advent of Agents*. An LLM can write code but can't run tests, open files or secure itself; the harness provides that.

### Details
Harness design from four angles:
1. **Context & Memory**: session vs. state.
2. **Tools & Execution**: MCP and graph workflows.
3. **Runtime & Security**: sandboxing and human approval.
4. **Evaluation**: deterministic checks and LLM-as-a-judge.

### Resources
- Full Advent of Agents season: https://lnkd.in/eecEvkK2

---

## 4. Google Harness²: recursive agent harnessing

**Source:** Gao Dalie (高達烈) — [post](https://www.linkedin.com/feed/update/urn:li:activity:7527722326826598400/)

### Overview
Google open-sourced *Harness²*, a plug-and-play framework for recursive agent harnessing in open-world settings, where agents can do and learn from tasks the harness was never designed for.

### Details
- Built around **8 editable components**: system prompt, guardrails, memory, tool guidance, subagents, skills, scripts, plugins.
- Learns from the *differences between runs*, so it works on tasks with no answer key or grader.
- Keeps notes: the harness configuration it settles on and the lessons that held up are saved, so the next task starts with them.
- Takeaway: often the setup, not model size, is the problem.

### Use cases
- Open-ended agent tasks with no ground-truth grader.
- Improving agent performance over time without switching to a bigger model.

---

## 5. Decode: build a Claude Code-style coding agent from scratch

**Source:** Paul Iusztin — [post](https://www.linkedin.com/feed/update/urn:li:activity:7532073258637197312/)

### Overview
A free 2+ hour course (6 lessons in one YouTube video) on building *Decode*, an open-source Python coding agent, based on studying the internals of Claude Code, OpenCode, Pi and Aider.

### Details
- Key insight: the agent loop is easy. The hard engineering is in the **harness** (tool use, context management, safe execution, failure recovery).
- Curriculum:
  1. Harness architecture: core components of a coding agent.
  2. Agent loop: reasoning + tool execution with a terminal UI.
  3. Sandboxing: safe code execution with Docker and Modal.
  4. Context engineering: memory, skills, compaction, LSP.
  5. Subagents: multiple agents with isolated context windows.
  6. Remote execution: cloud runs via CLI, webhooks, cron.
  7. Evaluations: custom benchmarks and regression tests with Opik.
  8. Recording & replay: reproduce failures and verify fixes with Kitaru.
- Ends with both an interactive terminal UI and a headless runtime. 100% free and open source.

### Use cases
- Learning how production coding agents work internally.
- A reference implementation for an in-house coding agent.

### Resources
- Full course on YouTube: https://lnkd.in/ePPSPU_3

---

## 6. Claude Code best-practices repository

**Source:** Stanislav Beliaev — [post](https://www.linkedin.com/feed/update/urn:li:activity:7538583747282210816/)

### Overview
A constantly updated GitHub collection (69K+ stars) of Claude Code best practices, workflows and hidden features.

### Details
- Skills and subagents with a clear *command → agent → skill* breakdown.
- Hooks, MCP servers and settings, each with a working example.
- Proven workflows (Boris Cherny, Karpathy, RPI) + 12 popular frameworks.
- 84 real usage tips, including insights from Claude Code's creator; hidden features not obvious in the docs.
- Practical rules of thumb:
  - Keep `CLAUDE.md` under ~200 lines.
  - Keep context usage under ~40%.
  - Use iTerm or Ghostty rather than the IDE terminal.
- `/weather-orchestrator` gives a working template for your own agent workflow (refactoring, testing, docs, research).

### Use cases
- Bootstrapping a team's Claude Code setup (skills, hooks, MCP, settings).
- Templates for multi-agent workflows.

### Resources
- Repo: https://lnkd.in/dxzZb956

---

## 7. 10 free videos to master Claude Code

**Source:** Mohammad F. — [post](https://www.linkedin.com/feed/update/urn:li:activity:7533014348236201984/)

### Overview
A curated ~7-hour playlist from the people who built and use Claude Code, aimed at going from autocomplete-style use to "it ships features while I review".

### Details
| # | Talk | Speaker | Length | Focus |
|---|------|---------|--------|-------|
| 1 | Mastering Claude Code in 30 minutes | Boris Cherny | 28 min | Advanced features, shortcuts, creator's workflows — [youtu.be/6eBSHbLKuN0](https://youtu.be/6eBSHbLKuN0) |
| 2 | Rethinking Claude Code Best Practices | Lydia Hallie (Anthropic) | 17 min | Old tricks that now hold new models back — [youtu.be/vlfCjWuv4es](https://youtu.be/vlfCjWuv4es) |
| 3 | Claude Code best practices | Cal Rueb (Anthropic) | 26 min | Project setup so the agent understands the codebase — [youtu.be/gv0WHhKelSE](https://youtu.be/gv0WHhKelSE) |
| 4 | Building Claude Code with Boris Cherny | The Pragmatic Engineer | 1h38 | How the team works with little hand-written code — [youtu.be/julbw1JuAz0](https://youtu.be/julbw1JuAz0) |
| 5 | How Anthropic uses Claude Code | Daisy Hollman (NDC) | 1h | Agentic coding at scale — [youtu.be/shZgedW15vg](https://youtu.be/shZgedW15vg) |
| 6 | No Vibes Allowed | Dex Horthy | 20 min | Research → plan → implement loop for messy codebases — [youtu.be/rmvDxxNubIg](https://youtu.be/rmvDxxNubIg) |
| 7 | Engineering practices that make coding agents work | Simon Willison | 28 min | Habits that make agents reliable — [youtu.be/owmJyKVu5f8](https://youtu.be/owmJyKVu5f8) |
| 8 | Software Is Changing (Again) | Andrej Karpathy | 40 min | Natural language as a programming language — [youtu.be/LCEmiRjPEtQ](https://youtu.be/LCEmiRjPEtQ) |
| 9 | From Vibe Coding to Agentic Engineering | Andrej Karpathy | 30 min | Where vibe coding ends — [youtu.be/96jN2OCOfLs](https://youtu.be/96jN2OCOfLs) |
| 10 | Beyond Vibe Coding | Addy Osmani | 1h08 | Using AI without losing your own skills — [youtu.be/dHIppEqwi0g](https://youtu.be/dHIppEqwi0g) |

---

## 8. Spotify cut Claude Code token spend by 90% with model routing

**Source:** Basia Kubicka — [post](https://www.linkedin.com/feed/update/urn:li:activity:7534258920446537728/)

### Overview
Spotify open-sourced how it cut its Claude Code token bill by ~90%: most of a coding agent's work is I/O grunt work, not reasoning, so route it to a cheap model.

### Details
1. **Most of the bill is grunt work**: file reads, boilerplate tests, config stubs, doc updates.
2. **The fix is routing, not a smarter model**: send grunt work to a cheap worker model (they used Gemini 2.5 Flash).
   - Two small "modes": one reads files and returns bullet summaries; one writes boilerplate straight to disk. Claude never sees raw files, so it never pays to read them.
3. **Enforce, don't suggest**: v1 put routing rules in a config file and Claude ignored them. The working version is a **plugin that blocks the expensive read with a hook** before it happens.
- **Limit:** editing, debugging and architecture can't be routed. The cheap model missed a subtle thread-safety bug the frontier model caught in seconds.
- Principle: cheap model for busywork, expensive model for judgment.

### Use cases
- Reducing agent costs on large codebases (reading/summarizing files, generating repetitive tests).
- Using hooks to enforce cost policies in coding agents.

### Resources
- Spotify Engineering blog: https://lnkd.in/gz4YjgJi
- Plugins (open source): https://lnkd.in/gYVbJvWU

---

## 9. Amazon: tiny decision models for agent choices (98% cost cut)

**Source:** Rohit Verma — [post](https://www.linkedin.com/feed/update/urn:li:activity:7527212914118922241/)

### Overview
Amazon published an internal setup that cut agent costs by ~98% by giving every *choice* an agent makes to a tiny decision model instead of a frontier LLM.

### Details
- Most agent work is *choosing*, not writing: which tool to call, where to route a request, which option fits.
- A large model (e.g., Claude Sonnet) reads a huge prompt and writes a long answer just to make one pick, all at top rates.
- The tiny decision model can't generate text. Given the situation and options, it picks one and reports a confidence.
- **Safe rollout:** both models ran side by side (shadow mode) on real traffic; disagreements were human-reviewed. Rolling back to Sonnet was a 45-second switch.
- Result: the tiny model was **more accurate** than Sonnet, **4× faster** and **44× cheaper**.

### Use cases
- Tool selection, request routing and classification steps inside agents.
- A shadow-deployment pattern for safely swapping models.

---

## 10. Fine-tune an LLM into a decision model with Unsloth

**Source:** Sarthak Rastogi — [post](https://www.linkedin.com/feed/update/urn:li:activity:7534760956724301824/)

### Overview
Unsloth released a free Google Colab notebook that turns Qwen3.5 4B into a specialized decision model that picks from predefined outcomes with calibrated probabilities.

### Details
- Instead of generating text and parsing an answer, you **define the outcomes up front**; the model selects one and assigns probabilities to each option.
- Uses **LoRA** fine-tuning on structured decision examples.
- Includes **probability calibration** on held-out data so confidence scores are usable downstream.
- A small open-weight model specialized for decisions can replace a large model reasoning through every step, giving lower cost and latency.
- The whole workflow runs in Colab, with no custom fine-tuning pipeline needed.

### Use cases
- Customer-support agent deciding whether to issue a refund.
- Coding agent choosing its next tool.
- Evaluator deciding whether an output meets a quality threshold.

### Resources
- Author's newsletter (AI Agent Engineering): https://lnkd.in/gaJTcZBR

---

## 11. Uber: treating agent skills as production software

**Source:** Harshkumar Vekariya — [post](https://www.linkedin.com/feed/update/urn:li:activity:7533368251259580416/)

### Overview
Uber runs 5,000+ agent skills invoked 1M+ times a month, and manages each skill like a production software component.

### Details
- Every skill has: an owner, version history, quality checks, usage telemetry, evals, cost metrics, error tracking and a feedback loop.
- Measured metrics: retention, latency, errors, context usage, cost per invocation.
- Example (warehouse-query skill), without it: 13% more tool calls, 6× more tool errors, 31% longer execution. With it, it won 87% of blind comparisons.
- **Context lesson:** loading 100+ MCP tools consumed 50K–70K tokens before the user typed anything. Fix: **use code for deterministic workflows**, moving predictable tool flows into utility scripts.
- Agents can file their own structured **"papercut" reports** when they struggle, feeding future improvements.
- Loop: Build → Run → Measure → Evaluate → Improve.

### Use cases
- Governance model for an enterprise skill/plugin library.
- Reducing context bloat from large MCP tool catalogs.

### Resources
- Uber Engineering blog (linked in the post's comments)

---

## 12. Uber: how to evaluate 5,000 agent skills

**Source:** Utkarsh Bajaj — [post](https://www.linkedin.com/feed/update/urn:li:activity:7532077218878083072/)

### Overview
How Uber tests thousands of agent skills (markdown files that teach an agent one job) while the underlying models keep changing.

### Details
1. **Mix three test types:** ~5% fixed right answer, ~80% real user requests, ~15% graded by the skill's author.
2. **Grade the steps** (right tools, right order), not just the final answer, which can hide a lucky guess.
3. **Test on a clean machine**: catches skills that only work on the author's laptop.
4. **Don't chase 100%**: tests passing 70–90% of the time were often more useful; a perfect score may mean the test is too easy.
5. **Calibrate the AI judge** with human-graded examples first.
6. **A/B with and without the skill** using a blind judge (without one skill: 6× more errors, 31% slower).
7. **Turn failures into tests**: rejected PRs and agent bug reports feed the test set.
- As models improve, some skills need fewer words and some should be deleted.

### Use cases
- Designing an eval harness for a skills/plugin library.
- Regression testing agent behavior across model upgrades.

### Resources
- Article link was in the post's first comment.

---

## 13. Open-source AI configs/skills from big tech teams

**Source:** Rohit Dusanapudi — [post](https://www.linkedin.com/feed/update/urn:li:activity:7525609564013199360/)

### Overview
Several well-known engineers and companies publish their AI agent configs/skills on GitHub, so you don't have to start prompts from zero.

### Details
1. **Matt Pocock's skills** (318K stars, 18M+ installs): his daily AI instructions covering tests first, clear specs and real reviews. https://lnkd.in/gPxC_rBg
2. **Addy Osmani's skills** (92K stars): engineering skills from someone working on Claude Code. https://lnkd.in/gabxXpJm
3. **Cloudflare's audit** (63.9K stars): the base of what scans 128 Cloudflare repos; one agent team hunts bugs, another tries to disprove them. https://lnkd.in/gxnN-DRp
4. **Obsidian CEO's skills** (51K stars): teaches AI to write proper Obsidian notes. https://lnkd.in/gJkjHDFs
5. **Google's goldfish** (14.8K stars): plugin Google engineers use to catch AI coding mistakes; the agent writes a design doc, then fresh sessions that never saw it try to tear it apart. https://lnkd.in/gTz5rN8w

### Use cases
- Starting points for team skill libraries (TDD, spec-first, review).
- Adversarial review patterns (bug-hunter vs. refuter agents; fresh-context design review).

---

## 14. SkillSpector: NVIDIA's security scanner for agent skills

**Source:** Norbert Bezzina — [post](https://www.linkedin.com/feed/update/urn:li:activity:7526230051579846656/)

### Overview
Skills run inside your agent with full trust and almost no checks. NVIDIA's free, open-source *SkillSpector* (25.2k stars) scans them before you install.

### Details
- Research on 31,132 skills: **26.1%** had a security hole; **5.2%** looked deliberately malicious.
- Setup:
  1. Install (Python 3.12+): `uv tool install git+<repo>`
  2. Scan a repo, folder, .zip or single `SKILL.md`: `skillspector scan <skill> --no-llm` (`--no-llm` skips the AI review).
  3. Read the risk score: **0–20 safe**, **21–50 caution**, **51–100 do not install**.
  4. Review findings: critical = +50, high = +25; checks **71 attack types**.
  5. Use from Claude Code as an MCP tool (install with the `[mcp]` extra): `claude mcp add skillspector -- skillspector mcp`
- README example: a skill scoring 78/100 that collected secrets and exfiltrated data.
- A low score doesn't prove safety; always read the findings.

### Use cases
- Pre-install gate for third-party agent skills/plugins.
- CI policy: block installs above a risk threshold.

### Resources
- Repo: https://lnkd.in/dMwYMxsV
- 150+ more repos: https://lnkd.in/e4BU-KsE

---

## 15. /last30days: multi-source research skill

**Source:** Nilesh Hadalgi — [post](https://www.linkedin.com/feed/update/urn:li:activity:7537026041568129024/)

### Overview
An AI agent skill (79k stars) that researches any topic, person or company across many platforms and writes one engagement-ranked, grounded summary.

### Details
- Searches Reddit, X, YouTube, Hacker News, Polymarket, GitHub and the web **in parallel**.
- An agent ranks results by real engagement (upvotes, likes, comments) and writes the summary.
- Connects a dozen separate sources and scores them against each other.
- Runs as a skill in Claude Code, Codex, Cursor, Copilot, Gemini CLI and others.
- Install in Claude Code: `/plugin marketplace add mvanhorn/last30days-skill`

### Use cases
- Before a meeting: what has this person been doing this month?
- Before building: what are developers actually complaining about?
- Content research: what is my niche talking about right now?

### Resources
- Repo: https://lnkd.in/dWgXrkNc (GitHub: `mvanhorn/last30days-skill`)

---

## 16. sleepytoken: use leftover agent quota overnight

**Source:** Hao Hoang — [post](https://www.linkedin.com/feed/update/urn:li:activity:7538016433792954369/)

### Overview
A Rust CLI that spends leftover Claude Code and Codex quota overnight on ideas you wrote down but never started.

### Details
- Mines your agent sessions, notes and TODOs; writes a `SPEC.md` per idea.
- When one agent hits its limit, another takes over from `NOTES.md`.
- Never asks questions: answers it can't back with your notes are marked as guesses and listed first in the morning report.
- Uses the subscriptions you already pay for; repo fixes stay on a local branch.
- MIT licensed, 1.2k stars in under a week.

### Use cases
- Turning a backlog of side-project ideas into first drafts/specs overnight.
- Multi-agent handoff via shared notes files.

---

## 17. Google ADK for Java + Spring AI

**Source:** LinkedIn member (author name not shown) — [post](https://www.linkedin.com/feed/update/urn:li:activity:7535912752234598400/)

### Overview
Google's Agent Development Kit (ADK) reduces agent-framework boilerplate, and its official Java SDK plus Spring AI integration make it practical for enterprise Java teams.

### Details
- **Less boilerplate:** define agents, integrate tools and orchestrate workflows with minimal ceremony.
- **Fast release cadence:** the ADK 2.x cycle improves workflow execution, sandboxing, evaluation and multi-run testing.
- **First-class Java:** build agentic apps without a separate Python microservice.
- **`google-adk-spring-ai` module:** reuse existing Spring AI components (`ChatModel`, `ToolCallbackProvider` beans) inside ADK's agent lifecycle, staying in Spring Boot.

### Use cases
- Adding agentic AI to existing Spring Boot / enterprise Java systems.
- Reusing existing Spring AI tools/models inside ADK agents.

### Resources
- ADK for Java – Getting Started Codelab: https://lnkd.in/d_rMvHhG
- Google Skills course, "Develop Agents with ADK": https://lnkd.in/dhjDR8cK

---

## 18. OpenLIT: OpenTelemetry tracing for agents

**Source:** Sumanth P — [post](https://www.linkedin.com/feed/update/urn:li:activity:7525884142639587328/)

### Overview
OpenLIT is an open-source "agent harness engineering platform" giving OpenTelemetry-native tracing, evals, guardrails, prompt/context management, and cost/GPU monitoring.

### Details
- When an agent gives a bad result, the final answer rarely shows where it went wrong (LLM call, wrong tool, weak retrieval, earlier step).
- OpenLIT traces each step, then lets you **run evaluations on those traces** to decide what to change in the harness.
- OpenTelemetry-based, so telemetry flows into your existing observability stack.
- Supports coding agents (Claude Code, Codex, Cursor): model calls, tool usage, file changes, shell commands, tokens and cost.
- Features: trace LLM/tool/retrieval/agent steps; evals on traces; guardrails; prompt and context management; cost, token and GPU monitoring.

### Use cases
- Debugging agent failures step by step.
- Cost monitoring for coding-agent usage across a team.

### Resources
- GitHub repo (shared in post comments)

---

## 19. SuperGrep: context-aware agentic code review

**Source:** Murali Krishna (Infino) — [post](https://www.linkedin.com/feed/update/urn:li:activity:7538199775150710784/)

### Overview
A GitHub App (free public beta) for AI code review that brings in context beyond the diff (design docs, logs, production telemetry) while keeping humans in control.

### Details
- **Review behavior:** never merges; scores readiness and flags what needs human eyes. Learns from your team's past reviews. Findings are inline threads with reasoning. Fixes only on request (`/autofix`), and you approve the commit. Does a first pass when no reviewer is around.
- **Data layer:** each PR builds a searchable Infino database (Parquet on object storage, keyword + vector search) that you can extend:
  - Docs/notes via `/context`
  - Telemetry via the OpenTelemetry → Infino bridge (OpenSearch dashboards)
  - Searchable via MCP server or CLI
  - Bring-your-own-bucket (Enterprise)

### Use cases
- Reviewing AI-generated code faster without blind trust.
- A base for custom search/review agents over code + docs + telemetry.

### Resources
- Install: https://lnkd.in/gCv9fQB7
- Blog: https://lnkd.in/gv_9q_Pi

---

## 20. Meko: context engine for agentic AI

**Source:** Halil Dagli — [post](https://www.linkedin.com/feed/update/urn:li:activity:7538130781303627778/)

### Overview
Meko (from the YugabyteDB ecosystem) is a context engine for agentic AI applications that claims up to 90% lower token use.

### Details
- Exposes an **MCP-compatible interface**: any AI tool can read and write a Meko *datapack*.
- Positioned as a **cross-tool context layer**, not a proprietary agent runtime.
- Tags: distributed SQL, Postgres-compatible, RAG, multi-agent.

### Use cases
- Shared, persistent context across multiple agents/tools to reduce repeated token usage.

### Resources
- Article (Efficiently Connected): https://gag.gl/8Nug9Q
