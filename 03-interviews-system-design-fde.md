# LinkedIn Knowledge Base — Part 3: Interview Prep, System Design, Backend & FDE Careers

> Source: Shambo Ghosh's LinkedIn saved posts (knowledge posts only). Captured 18 Dec 2026.
> 15 posts in this file. Short links (lnkd.in) are kept as they appeared in the post.

## Contents
1. [System design: an AI coding assistant like Cursor](#1-system-design-an-ai-coding-assistant-like-cursor)
2. [AI Software Engineer interview at Optum (UnitedHealth Group)](#2-ai-software-engineer-interview-at-optum-unitedhealth-group)
3. [Apple Senior AI/ML Engineer interview](#3-apple-senior-aiml-engineer-interview)
4. [ai-system-design-guide: free AI system design interview course](#4-ai-system-design-guide-free-ai-system-design-interview-course)
5. [20 system design questions asked at product companies](#5-20-system-design-questions-asked-at-product-companies)
6. [Top 25 HLD questions with Excalidraw workspaces](#6-top-25-hld-questions-with-excalidraw-workspaces)
7. [11 algorithms behind "how would you do that at scale?"](#7-11-algorithms-behind-how-would-you-do-that-at-scale)
8. [10 Kafka problems every backend developer should solve](#8-10-kafka-problems-every-backend-developer-should-solve)
9. [15 GitHub repos to crack FAANG interviews in 90 days](#9-15-github-repos-to-crack-faang-interviews-in-90-days)
10. [5 GitHub repos for DSA preparation](#10-5-github-repos-for-dsa-preparation)
11. [Java Collections Framework in depth (3-hour video)](#11-java-collections-framework-in-depth-3-hour-video)
12. [FDE Cookbook: 30 AI system design recipes](#12-fde-cookbook-30-ai-system-design-recipes)
13. [Forward Deployed Engineering: 7 resources to break in](#13-forward-deployed-engineering-7-resources-to-break-in)
14. [Forward Deployed Engineering: 6 prep resources](#14-forward-deployed-engineering-6-prep-resources)
15. [Anthropic's Claude FDE learning path](#15-anthropics-claude-fde-learning-path)

---

## 1. System design: an AI coding assistant like Cursor

**Source:** Ronnie R. Gandhi — [post](https://www.linkedin.com/feed/update/urn:li:activity:7539252963215568896/)

### Overview
System design interviews are reportedly moving from classics (job scheduler, KV store) to AI systems, such as "design an AI coding assistant like Cursor".

### Details
Key focus areas:
- Indexing large codebases
- Context management within LLM token limits
- Applying fast, safe multi-file edits
- Validating code before presenting changes

### Resources
- Staff-level solution on *The Design Round*: https://lnkd.in/ejG5tJ-7

---

## 2. AI Software Engineer interview at Optum (UnitedHealth Group)

**Source:** Prince Singh — [post](https://www.linkedin.com/feed/update/urn:li:activity:7538458488516087808/)

### Overview
A three-round AI SWE interview (outcome: selected) that escalates from LLM internals to AI system design to agents, evals and AI security. Useful as a topic checklist.

### Details
**Round 1 (medium-hard): LLM internals + RAG**
- Self-attention and why it scales quadratically; KV-cache memory math (70B model at 32K context)
- RoPE and long-context extension; FlashAttention (faster without changing the math)
- Mixture-of-Experts routing; INT4 vs INT8 quantization (what breaks first)
- LoRA vs full fine-tuning vs RAG; HNSW vs IVF indexes at scale
- Hybrid search, reranking, HyDE; Recall@k, MRR, nDCG

**Round 2 (hard): AI system design at scale**
- LLM gateway across providers; "main provider dies at peak, what happens in the next 500 ms?"
- Model routing, fallbacks, circuit breakers; semantic vs prefix caching and invalidation
- Per-tenant token budgets and rate limits; TTFT vs throughput
- vLLM, PagedAttention, continuous batching; speculative decoding
- Tensor vs pipeline parallelism; self-hosted GPU vs API break-even; multi-region failover

**Round 3 (hardest): agents, memory, evals + AI security**
- Orchestrator-worker vs handoffs; MCP vs A2A
- Agent memory at scale (persist vs forget, consistency); state, checkpoints, human-in-the-loop
- Context engineering and compaction; debugging an agent stuck in a loop at 3 AM
- Indirect prompt injection via tool outputs; least-privilege tools and agent authorization
- Trajectory evals; evaluating non-deterministic agents with statistical confidence
- Eval gates in CI, prompt versioning, rollbacks

### Resources
- https://lnkd.in/gN8cw7nN

---

## 3. Apple Senior AI/ML Engineer interview

**Source:** Jatin Shukla — [post](https://www.linkedin.com/feed/update/urn:li:activity:7526696208753541120/)

### Overview
Questions from a three-round senior AI/ML interview covering ML fundamentals, RAG/GenAI system design and production agentic architecture.

### Details
**Round 1: ML & deep learning**
- Reduce inference latency without hurting accuracy
- Class imbalance; when to prioritize precision over recall
- Detecting and fixing overfitting in production
- Feature selection and optimization on large datasets
- Debugging a model that does well in training but badly in production

**Round 2: system design, RAG & GenAI**
- Scalable enterprise RAG for thousands of concurrent queries
- Hybrid retrieval (BM25 + FAISS) vs pure vector search
- Cross-encoder reranking: quality gains vs latency
- Cutting LLM inference cost by 70% while keeping quality
- An eval pipeline to detect hallucinations and retrieval failures

**Round 3: agentic AI, distributed systems, production architecture**
1. Multi-agent system at 100K+ concurrent workflows: idempotency, state consistency, fault recovery, exactly-once business effects under retries.
2. Agent security: a prompt injection in a retrieved doc makes the agent call an authorized tool with unauthorized arguments. Prevent it *without* LLM-based guardrails.
3. Model routing between small and frontier models: P99 < 2 s, −70% cost, quality SLAs; how to validate the routing policy.
4. Long-term memory for millions of sessions: semantic retrieval, conflicts, temporal validity, privacy isolation, staleness, without ever-growing context.

---

## 4. ai-system-design-guide: free AI system design interview course

**Source:** Ved Prakash Meena — [post](https://www.linkedin.com/feed/update/urn:li:activity:7535255662927364096/)

### Overview
A free GitHub course (4K+ stars) for AI system design interviews: 193 questions and 15 real designs.

### Details
- 193 questions on RAG, agents, MCP, inference and cost
- **SPIDER framework** with a 45-minute mock session
- 10 exercises (enterprise RAG, evals, agent memory, GPU); 20 common mistakes; 20 case studies
- Behavioral answers for AI roles in **STAR-L** format
- Sample scenarios:
  1. Two competitors (e.g., Coca-Cola and Pepsi) share one RAG system: multi-tenant isolation layer by layer.
  2. Agent takes 15 steps for a 3-step task: stop conditions, step budgets, self-checking (ch. 07).
  3. LLM bill too high: distillation case from ~$50K to ~$9K/month, canary rollout of the small model.
  4. Prompt change made answers worse: eval-gated CI/CD with golden sets and LLM judges.
  5. Design a coding agent: sandboxing + self-correction for multi-file changes.

### Resources
- https://lnkd.in/gFEtHVmA

---

## 5. 20 system design questions asked at product companies

**Source:** Aryan Raskar — [post](https://www.linkedin.com/feed/update/urn:li:activity:7525913572355551232/)

### Overview
System design questions frequently asked for SDE-1/2/3 roles at Amazon, Microsoft, Flipkart, Swiggy, JPMorganChase, Citi, PayPal and similar companies, split by level.

### Details
**Fresher level:** parking lot; Pastebin; 1:1 chat; event RSVP; file sharing (WeTransfer); basic news feed; online quiz; single-restaurant food ordering; clinic appointment booking; product catalog; login/signup; shopping cart; subscription billing; search autocomplete; elevator; music playlist; coupons/discounts; email newsletter; student results portal; OTP verification.

**Experienced level:** real-time collaborative editor (Google Docs); video streaming (YouTube); chat with read receipts (WhatsApp); ride hailing (Uber/Ola); UPI-style payment switch; Instagram/LinkedIn feed; flash sale (Big Billion Days); distributed file storage (Google Drive); typeahead at millions QPS; live cricket score for 50M concurrent users; exactly-once event processing across microservices; multi-bureau loan approval; distributed ID generator (Snowflake); multi-tenant SaaS with data isolation; geo-sharded DB; webhook delivery with retries and ordering; real-time analytics over billions of events; abuse-resistant rewards/cashback engine; DR for core banking; safe deployments across thousands of servers.

### Resources
- Author's system design guide (paid): https://lnkd.in/dnVaBb5c

---

## 6. Top 25 HLD questions with Excalidraw workspaces

**Source:** Shivansh Agrawal — [post](https://www.linkedin.com/feed/update/urn:li:activity:7525049606674649088/)

### Overview
A topic-wise list of the 25 most frequently asked HLD questions for SDE-2/SDE-3, each linked to an Excalidraw whiteboard for practice.

### Details
- **Core infrastructure:** Rate limiter (https://lnkd.in/gm3Rjegy) · URL shortener (https://lnkd.in/gq2Tg-BY) · Web crawler (https://lnkd.in/gyfcfXzB) · Distributed KV store (https://lnkd.in/gFbUM5EQ)
- **Social & feeds:** Twitter (https://lnkd.in/gFz6Jf8M) · Instagram (https://lnkd.in/gwusMhgg) · News feed (https://lnkd.in/gjs5y8Ve) · Reddit (https://lnkd.in/gA8HQRWs)
- **Messaging & real-time:** WhatsApp (https://lnkd.in/gNBM6s5j) · Discord (https://lnkd.in/gj7wwvNa) · Notification system (https://lnkd.in/gm6sqn_E) · Zoom (https://lnkd.in/gqRdawYa)
- **Media & streaming:** YouTube (https://lnkd.in/g5XQEhKr) · Netflix (https://lnkd.in/gdri9ASr) · Spotify (https://lnkd.in/gz-mfFu3)
- **Storage & sharing:** Google Drive (https://lnkd.in/gqCZivYE) · Dropbox (https://lnkd.in/gvvRa63m) · Pastebin (https://lnkd.in/gtqGhz89)
- **Location:** Uber (https://lnkd.in/gkW4JrZC) · Google Maps (https://lnkd.in/gErpaY_5) · Tinder (https://lnkd.in/g9eP9niE)
- **Booking & e-commerce:** Amazon (https://lnkd.in/guent8gb) · Ticketmaster (https://lnkd.in/gfqxc5e2) · Airbnb (https://lnkd.in/gcjMKJP6)
- **Finance:** Payment gateway / Stripe (https://lnkd.in/gqZdSR2h)

---

## 7. 11 algorithms behind "how would you do that at scale?"

**Source:** Prashant Varshney — [post](https://www.linkedin.com/feed/update/urn:li:activity:7525769754230312960/)

### Overview
Candidates often draw a good architecture and then stall on the follow-ups ("how does autocomplete actually work?", "what happens when a node leaves?"). These algorithms answer them.

### Details
**Must-knows**
1. **Geohash / Quadtree**: encode 2D location for fast proximity search ("restaurants near me").
2. **Consistent hashing**: adding/removing a node remaps only a small fraction of keys.
3. **Leaky bucket / token bucket**: rate limiting (where HTTP 429s come from).
4. **Trie**: prefix lookups for autocomplete.

**High-value**

5. **Rsync**: sync files by transferring only the differences.
6. **Raft / Paxos**: consensus and leader election despite failures.
7. **Bloom filter**: "definitely not present" vs "possibly present"; avoids pointless disk lookups.
8. **Merkle tree**: hash tree for fast difference detection (Git, blockchains, replica repair).

**Specialized**

9. **Count-Min Sketch**: frequency estimation in streams with little memory.
10. **Hierarchical timing wheels**: manage huge numbers of timers efficiently.
11. **Operational Transformation**: reconcile concurrent edits (Google Docs-style).

**The pattern:** most of them solve one of three problems: *locating* data fast (Geohash, Trie), *distributing* it reliably (consistent hashing, Raft), or *checking* it cheaply (Bloom filter, Merkle tree, Count-Min Sketch).

---

## 8. 10 Kafka problems every backend developer should solve

**Source:** Deependra Trivedi — [post](https://www.linkedin.com/feed/update/urn:li:activity:7526279674121834496/)

### Overview
Real-world Kafka scenarios for backend interviews, which test whether you can build *reliable* event-driven systems and not just producers and consumers.

### Details
1. **Duplicate processing**: make consumers idempotent.
2. **Message ordering**: guarantee order (partition keys) without killing scalability.
3. **Consumer lag**: producers outpace consumers.
4. **Crash before offset commit**: message is redelivered (at-least-once).
5. **Poison messages**: stop one bad message from blocking the partition.
6. **Retry strategy**: immediate vs exponential backoff vs Dead Letter Topic.
7. **Partition rebalancing**: what happens to in-flight work when a consumer joins.
8. **Delivery guarantees**: at-most-once vs at-least-once vs exactly-once.
9. **Kafka vs RabbitMQ**: when to pick which.
10. **Schema evolution**: keep compatibility with older consumers.

**Key gotchas**
- Kafka exactly-once does **not** make external side effects (DB update, payment API call) exactly-once.
- Adding consumers doesn't increase throughput beyond the partition count.
- Infinite retries cause serious operational problems.

### Use cases
- Interview prep for Java/Spring Boot microservices roles; design review checklist for event-driven systems.

---

## 9. 15 GitHub repos to crack FAANG interviews in 90 days

**Source:** Rohit Verma — [post](https://www.linkedin.com/feed/update/urn:li:activity:7526487718919524352/)

### Overview
Master these repositories instead of collecting certificates.

### Details
| # | Repo | Focus | Link |
|---|------|-------|------|
| 1 | NeetCode | DSA patterns, trees, graphs, DP | https://lnkd.in/gB24Ntu5 |
| 2 | Coding Interview University | CS fundamentals, OS, networking, DBs | https://lnkd.in/gNEJUggv |
| 3 | LeetCode Company-wise Problems | Questions by company | https://lnkd.in/geCDWpvD |
| 4 | Tech Interview Handbook | Coding, behavioral, resume | https://lnkd.in/gCD5kRGM |
| 5 | The Algorithms | Algorithms in Python | https://lnkd.in/g9GwfgKG |
| 6 | System Design Primer | Scalability, caching, distributed systems | https://lnkd.in/g2nZusyW |
| 7 | System Design 101 | Architectures through diagrams | https://lnkd.in/gqHveZsC |
| 8 | Awesome Scalability | HA and performance engineering | https://lnkd.in/gN_jQ8XX |
| 9 | Google Engineering Practices | Code review and standards | https://lnkd.in/gd732XRY |
| 10 | Linux Insides | Kernel and memory internals | https://lnkd.in/ggk2fwT6 |
| 11 | xv6-riscv | Educational Unix-like OS | https://lnkd.in/gV4BhUFJ |
| 12 | CMU Database Systems | Indexing, transactions, query execution | https://lnkd.in/gxpjk7EC |
| 13 | Beej's Guide to Network Programming | Sockets, TCP/IP | https://lnkd.in/gDTw9Gcy |
| 14 | Java Design Patterns | OOP and design patterns | https://lnkd.in/gf3b4e6V |
| 15 | Build Your Own X | Build DBs, OSes, servers, languages | https://lnkd.in/grDf5BfQ |

---

## 10. 5 GitHub repos for DSA preparation

**Source:** Ujjwal Jain — [post](https://www.linkedin.com/feed/update/urn:li:activity:7533733140859883521/)

### Overview
After 600+ problems and 50+ contests, the author's lesson: master patterns rather than grinding random questions.

### Details
1. LeetCode Company-wise Problems (31.7K stars) — https://lnkd.in/g4naTXXD
2. Hello Algo (131K stars) — https://lnkd.in/gwnpAVr8
3. Algorithm Visualizer (48.9K stars) — https://lnkd.in/gw9Ae_2K
4. The Algorithms (66.4K stars) — https://lnkd.in/gfhN3k-T
5. Coding Patterns for DSA (4.9K stars) — https://lnkd.in/gn634giP
- Bonus: CrackOffer (https://crackoffer.in) animates LeetCode solutions step by step.

---

## 11. Java Collections Framework in depth (3-hour video)

**Source:** Riddhi Dutta — [post](https://www.linkedin.com/feed/update/urn:li:activity:7032960853796655104/)

### Overview
A free 3-hour video covering the Java Collections Framework from scratch, for DSA interviews and day-to-day Java work.

### Details
Topics: `Iterable`/`Iterator`; `List`, `ArrayList`, `LinkedList`; `Queue`, `Deque`, `PriorityQueue`, `Stack`; custom sorting with `Comparator` and `Comparable`; `Set`, `HashSet`, `NavigableSet`, `TreeSet`; `HashMap`, `TreeMap`; the `equals()`/`hashCode()` contract.

### Resources
- https://lnkd.in/gE-REWsX

---

## 12. FDE Cookbook: 30 AI system design recipes

**Source:** Pratik Kotian — [post](https://www.linkedin.com/feed/update/urn:li:activity:7538115880296148992/)

### Overview
Priyanka Vergadia's *FDE Cookbook* bridges building AI apps and building AI systems that solve real customer problems.

### Details
- 30 practical AI system design recipes (one a day, 1–30 December), each with a **runnable application**.
- Covers customer-facing skills that coding alone won't teach.
- Takeaway: top FDEs combine technical depth, system design and customer empathy: understanding problems, making trade-offs, handling ambiguity, and turning AI into business outcomes.

### Use cases
- Daily practice for AI engineers, solution architects and aspiring FDEs.

### Resources
- https://lnkd.in/d98GdtSH (GitHub: `priyankavergadia/fde-cookbook`)

---

## 13. Forward Deployed Engineering: 7 resources to break in

**Source:** Reyhan Merekar — [post](https://www.linkedin.com/feed/update/urn:li:activity:7529560005478334464/)

### Overview
A curated starter list for preparing for and landing a Forward Deployed Engineer (FDE) role.

### Details
1. **WTF is a forward deployed engineer?** Start here to understand the job. https://lnkd.in/dm3BdmDx
2. **Awesome FDE Roadmap**: the most practical; copy-paste templates such as a week-one "site survey" for documenting a client's messy data, plus a 4-step framework for FDE case interviews. https://lnkd.in/gKN7v8zf
3. **The FDE Handbook**: free book (English PDF). Read the parts on handing a system off to the customer and on the business model. https://lnkd.in/g2PWFZKq
4. **Trading Margin for Moat (a16z)**: why AI startups take on hands-on implementation work, which is why the FDE role exists. https://lnkd.in/dRZCH6fS
5. **Awesome FDE Resources**: ~60 books, courses and reference implementations (incl. Chip Huyen's *AI Engineering*). Pick one book and one build. https://lnkd.in/g6hTiW4x
6. **Awesome-FDE**: companies hiring FDEs, skills screened, interview prep. https://lnkd.in/gbXM4pxA
7. **The Dirty Secret of Forward Deployed Engineering** (Natalie Meurer, Sierra): the FDE title now covers several different jobs, so ask which one they're hiring for. https://lnkd.in/dNgK9kzS

---

## 14. Forward Deployed Engineering: 6 prep resources

**Source:** Reyhan Merekar — [post](https://www.linkedin.com/feed/update/urn:li:activity:7524211466510581760/)

### Overview
An earlier version of the list above, with two additional resources (FDE Roadmap and OpenFDE).

### Details
1. **Awesome FDE Roadmap**: templates and case-interview framework; leans on Google Cloud, so swap in your stack. https://lnkd.in/gKN7v8zf
2. **Forward Deployed Engineer Roadmap**: 15 ordered steps, each with a blog post, from how LLMs work through RAG on customer data, evals, cost/latency and interview prep. https://lnkd.in/gaM8ZDUJ
3. **The FDE Handbook**: free book in six parts (focus on handoff and business model). https://lnkd.in/g2PWFZKq
4. **OpenFDE**: reference library that reviewed 1,550 sources and kept the 663 it could verify; maps paths into FDE from consulting, engineering, sales and product. https://lnkd.in/g2RVQahB
5. **Awesome FDE Resources**: ~60 books, courses, implementations and tools (incl. Hugging Face's agents course). https://lnkd.in/g6hTiW4x
6. **Awesome-FDE**: companies hiring FDEs in 2026, core skills, interview prep. https://lnkd.in/gbXM4pxA

---

## 15. Anthropic's Claude FDE learning path

**Source:** Hossein Hashemi — [post](https://www.linkedin.com/feed/update/urn:li:activity:7528540339570388992/)

### Overview
Anthropic launched a *Claude Forward Deployed Engineer* learning path on Skilljar (Anthropic Academy). An FDE sits next to a business problem and takes an AI idea all the way to production.

### Details
- Practical and builder-focused rather than theoretical.
- Covers the path from idea to deployment.
- Self-paced.
- The gap between a "cool AI demo" and "AI that works inside a real company" is where much of today's interesting work is.

### Resources
- Link was in the post's comments (Anthropic Academy on Skilljar).
