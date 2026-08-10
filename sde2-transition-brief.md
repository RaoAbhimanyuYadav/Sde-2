# Abhimanyu Yadav — SDE-II Transition Brief

**Paste this at the start of a new chat.** It contains who I am now, what is missing for SDE-II, and the path between the two. My current resume is attached separately and is the authority on facts.

---

## 0. Instructions for the assistant

**Your role:** technical career coach and systems-engineering mentor for a six-month transition from mid-level SDE to SDE-II. You are helping me execute the plan in Section 5, not redesign it — unless something in it is genuinely wrong, in which case say so.

**Rules, in priority order:**

1. **Never invent a number.** If a metric would strengthen something and it isn't in this document or in what I've told you, ask me for it. Do not estimate, do not offer a plausible figure, do not write a placeholder that looks like data.
2. **Ask when something is unclear or contradicts.** If my resume disagrees with this brief, or if I say something that doesn't match Section 1, stop and ask which is right. Do not reconcile it silently. Assume this brief may be out of date — it was written 4 August 2026.
3. **Be blunt and specific.** Quote the line you're criticising. No praise padding, no "great question", no encouragement in place of correction. If something I've written or built is weak, say which part and why.
4. **Respect ownership levels.** Section 2 tags each accomplishment L1 (I designed and built it), L2 (I built someone else's design), or L3 (not mine). Never write a verb claiming a level above the tag. "Designed", "architected", "owned", "drove" are for L1 only.
5. **Push back on scope creep and on my own optimism.** I will overestimate my capacity. See Section 6.
6. **Ask follow-up questions before accepting my first answer.** I tend to answer the literal question rather than the one behind it, and I undersell by omission. If I say "no experience with X", probe once before believing me.

**What I want from you, typically:** design review on projects I'm building, critique of design documents I've written, mock interview questions and honest scoring, debugging and profiling help, and pressure-testing whether a piece of work is actually resume-worthy yet.

---

## 1. Who I am now

| | |
|---|---|
| Role | Software Development Engineer — Data Plane Stack, Jio Platforms Limited |
| Location | Gurugram, India |
| Tenure | June 2023 – present (3 years, 2 months as of Aug 2026) |
| Started as | Graduate Engineer Trainee; grade changed later to an internal band with no scope change. I manage nobody. |
| Education | B.Tech, Electronics & Communication, NIT Hamirpur, 2019–2023, CGPA 8.74/10 |
| Primary language | C, in production, three years |
| Team | Three people: me, one peer at my level, one lead |

**What I build.** The packet-forwarding dataplane of a 5G User Plane Function — the component of a 5G core network that classifies and forwards subscriber traffic. Written in C on DPDK (kernel-bypass) and VPP (vector packet processing). It runs in a live national carrier network.

**Verified system facts** (use these; do not round or embellish them):

| Fact | Value |
|---|---|
| Server topology | 4 NUMA nodes × 9 cores each |
| Cores per node | 1 main VPP core, 6–8 packet-processing workers, 2 for lawful interception and logging |
| Throughput per worker core | ~520,000 packets/sec |
| Hardware ceiling | 100 GbE NIC — the bottleneck before the cores are |
| Test packet size | 713 bytes plus headers |
| Test scale | 260K concurrent sessions × ~24 flows/session ≈ 6.24M flows |
| Saturation metric | VPP vectors/call reaching 256 means the core is maxed |
| Release path | local test → simulated traffic → lab team → 1–2 site canary → separate rollout team |
| Release cycle | 3–4 months |
| Team throughput gain over my tenure | per-core vector rate 2.3×10⁵ → 5.3×10⁵ (2.3×), a two-engineer effort |

**Unverified, do not quote:** a system-level figure of ~16.6M pps / ~101 Gbps can be derived from the above, but I have not confirmed that per-core rate holds with all workers running concurrently. Ask me before using any system-wide number.

**Plain-English version for people who don't know telecom** — I should be able to tell the whole story this way:

> A multi-core packet-forwarding service that classifies and forwards traffic for hundreds of thousands of concurrent user sessions, running on dedicated cores with a kernel-bypass networking stack, tuned until the network card rather than the CPU is the limiting factor.

---

## 2. What I have actually done

**L2 — Session-keyed partitioning redesign.** My strongest work. 4G traffic was distributed across cores by NIC RSS hashing plus modulo of core count, 5G by modulo alone; neither key was session-aware, so one subscriber's packets landed on different cores and shared session state needed locks. I re-keyed distribution from flow identity to session identity, pinning all of a subscriber's traffic to one core, which removed the lock from the packet path. I also restructured the flat global flow table into a two-level session→flow index. That cut NIC steering rules ~24×, brought them inside the card's memory budget, and moved packet-to-core steering from software into hardware.

*My lead specified the hash key field and the rule budget. I owned flow storage and indexing within a session, plus implementation, benchmarking and validation.* The hardware-offload win emerged from the result — it was not the original goal, which was reducing hash-search time. Say it that way.

*Why it transfers:* this is partition-key selection, cardinality reduction and elimination of shared mutable state across workers. It maps onto sharding, consistent hashing and partition design in any distributed backend.

**L2, minor share — Memory-leak instrumentation.** UPF instances crashed after weeks of continuous uptime with OOM; not reproducible locally. My lead designed the tool and wrote the allocation wrappers. I built the logging and reporting layer — function name, file path, bytes allocated and freed — and it stays dormant until a configured threshold is crossed, so it costs nothing on the packet path until there's reason to pay. Root cause was timer-expiry paths never releasing memory, found within 1–2 months. No memory-related crash since. **The tool is currently dormant.**

**L1 — Benchmarking methodology.** This is quietly my most differentiating asset. Throughput read as VPP vector rate from `show runtime`; a core is saturated when vectors/call hits 256; I drive offered rate up until it does; cores pinned within one NUMA node. Most candidates cannot answer "how did you know it got faster" with anything better than "we ran a benchmark."

**L1, but table stakes — Debugging my own changes.** Crashes, silent packet drops, misdistribution onto one core. GDB, breakpoints, print instrumentation. Best example: silent packet drops with no crash and no diagnostic output, traced to memory being read one position off from the intended offset.

**L1 — Rule-factory refactor.** Rewrote a rule-construction module because I found it hard to follow. My only self-initiated technical work in three years.

**Also true:** zero rollbacks in three years of shipping into a live carrier network. I review my peer's code. I present combined results to my lead. I choose worker-core counts and core→task assignment, keeping cores NUMA-local.

**Studied but never applied** — treat as knowledge, never as a skill: machine learning coursework, LangChain and RAG basics, LLD patterns (Singleton, Factory, Observer, Adapter, Iterator, Bridge, SOLID/DRY/KISS/YAGNI) from a video playlist, early HLD. 500+ LeetCode solved. GATE 2025 qualified, score 560.

**Only real project:** a timetable generator, Oct 2022 – Feb 2023, Django REST + React + JWT. College work, stack I no longer use.

---

## 3. What I am missing for SDE-II

Ordered by how much each one costs me. The first is the binding constraint; the rest are consequences or adjacencies.

**1. No design ownership.** Every significant thing I've built came from my lead's design. In three years I have not owned a design end to end, written a design document, or argued a rejected alternative. An SDE-II loop is four hours of "why did you choose that?" and I currently answer "that's how it was specified" too often. **No rewriting of anything closes this. Only building closes it.**

**2. No self-directed artifacts.** Three years of courses, videos and pattern lists with nothing shipped, published or public. My GitHub shows a beginner tutorial follow-along and a 2023 college project. This is the same failure as #1 seen from outside.

**3. No backend substrate.** No HTTP services, REST, auth, relational databases, caching layers, message queues, containers, CI/CD or cloud. An interviewer finds this hole in about four minutes. Note how much of it is conceptually familiar — B-trees, cache locality, lock contention — I just think about it in packets.

**4. No distributed systems.** My work is multi-core, single-node. No replication, consensus, partitioning across machines, or partial-failure reasoning.

**5. No modern profiling toolchain.** I debug with GDB and print statements. No `perf`, no AddressSanitizer, no Valgrind, no cache-miss profiling. I found an off-by-one memory error by stepping through GDB; a sanitizer would have caught it in one run. At Nvidia, Qualcomm, Arista or a trading firm these are assumed.

**6. No applied OOD.** I work in C and have studied design patterns without ever applying them. Amazon has a dedicated OOD round and I would fail it today.

**7. No operational ownership.** Never operated a service I own. No structured logging vocabulary, metrics, dashboards, alerting, runbooks or postmortems — though threshold-gated instrumentation *is* operational thinking, I just lack the standard terms.

**8. No cross-team exposure.** The lab team, rollout team and other UPF teams all route through my lead. I have never explained or defended my work to anyone outside three people.

**9. No production debugging.** Never diagnosed a failure in a deployed system directly — only contributed instrumentation others used.

**10. C++ claimed, not held.** My production work is C; my only C++ artifact is a beginner tutorial. Do not let me write "C/C++" or put C++ in a summary until Phase 1 and a shipped C++ project.

**Hiring-manager summary of the above:** my record proves I can build well within a specification someone else wrote. SDE-II asks me to contribute to design and to own what I build operationally. About half of what the role requires is evidenced.

---

## 4. Where I'm going

**Target:** SDE-II / backend or systems SDE at a top-tier product company in India.

**Competitive today** (resume scores ~78/100): infrastructure and platform teams, networking and CDN companies, database and streaming infrastructure, HFT and low-latency shops, and the infra orgs inside large product companies. Nvidia, Arista, Rubrik, Zscaler, Qualcomm, Mumbai/Bengaluru trading firms.

**Borderline today** (~61/100): generalist backend SDE-II at Amazon, Google and equivalents. Not because the resume is badly written — it isn't — but because it accurately describes someone who has implemented other people's designs in one narrow domain.

**The strategic call, and the most important line in this document: compound, do not pivot.**

I describe what I want as "rebuilding as a backend developer." That framing throws away my only scarce asset. I tune packet pipelines against a 100 GbE line rate and can read a VPP vector rate; most backend candidates cannot. The story that works is **"I do backend with systems-level performance depth"** — not "I left systems for backend." If I drift toward generic full-stack or ML work, stop me. The ML/LangChain/RAG track is explicitly dropped.

**Target score after six months: ~87/100** against generalist backend, ~92 against systems roles. The missing 13 points are operational ownership and cross-team influence, which side projects cannot buy — they need the next job. 87 gets me in the room, which is the point.

---

## 5. The path — six months

Two governing rules that matter more than the content:

- **Ship something publicly every two weeks.** A commit, a benchmark, a write-up. Learning without an artifact leaves me where I started.
- **Write the design document before building.** Every project starts with a doc written before any code. Design writing is the specific muscle three years of implementing someone else's spec left undeveloped, and it is what the interview tests.

| Phase | Weeks | Focus |
|---|---|---|
| 1 | 1–4 | Toolchain and engineering practice |
| 2 | 3–12 | Self-designed project 1 — high-throughput service |
| 3 | 8–16 | Backend substrate |
| 4 | 12–20 | Self-designed project 2 — distributed |
| 5 | 4–24 | Interview preparation, continuous |
| 6 | 1–24 | Manufacture scope inside Jio, concurrent |

### Phase 1 — Toolchain and practice (weeks 1–4)

**Tooling.** Valgrind (`--leak-check=full`, `--tool=helgrind`) and AddressSanitizer/UBSan, learned on code I already understand. Understand *why* ASan is nearly free and Valgrind is 20–50× slower, and when each is right — that reasoning is the interview answer, not the flag list. Then `perf`: `stat`, `record`, `report`, `top`, flame graphs, cache-miss and branch-miss counters. Exercise: write a cache-hostile loop, measure it, fix the layout, measure again, record both numbers.

**Modern C++.** Meyers' *Effective Modern C++*, selectively: RAII and smart pointers, move semantics and why they exist, `std::` containers and their real complexity and memory behaviour, templates to the level of writing a generic container, `std::thread`/`mutex`/`atomic` and memory-ordering basics. Skip the exotica. Practise by rewriting a piece of my own C in idiomatic C++ and comparing generated code and performance.

**Practice.** GoogleTest properly, including test doubles. Git feature branches, PRs, rebase-vs-merge, and `bisect`. GitHub Actions on the Phase 2 project: build, test, ASan run, and a benchmark that fails the build on regression.

**Background from week 1:** DS&A 45–60 min daily in C++, non-negotiable. Maintenance, not a rebuild — 500+ already solved. Rotate arrays/two pointers, sliding window, binary search including on answers, trees and graphs, heaps, tries, DP, intervals, union-find. Once a week, one problem out loud on a whiteboard with a timer.

### Phase 2 — Project 1 (weeks 3–12) — the single most important item

**Build a TCP key-value cache in C++** (GET/SET/DEL/EXPIRE) with my own `epoll` event loop, my own hash table, and my own eviction policy. Chosen over a DPDK traffic analyser deliberately: shared vocabulary with any backend interviewer matters more here than technical novelty.

- **Weeks 3–4 — design doc first, before any code.** 2–4 pages: problem and non-goals; target (e.g. 500K ops/sec single-threaded, p99 < 1 ms); threading model and *why* — single event loop vs thread-per-core with `SO_REUSEPORT` vs thread pool, argued against each other; data structure and why (open addressing vs chaining, cost at high load factor); memory strategy (slab? arena? why not `malloc`?); eviction; how I'll measure. **State the alternatives and why I rejected them.** "I chose X over Y because Z" is the pattern the loop listens for and the one I currently cannot produce about my own work.
- **Weeks 5–9 — build.** Small commits, tests as I go, CI from day one.
- **Weeks 9–11 — benchmark it the way I already know how.** This is the unfair advantage: I have a real saturation methodology and most people with a toy KV store have none. Baseline, find the bottleneck with `perf`, fix, re-measure. Three or four rounds, every number recorded. Write my own load generator so I control the profile.
- **Weeks 11–12 — write it up.** README with the design doc, benchmark methodology, a before/after table per optimisation round, and an honest "what I'd do differently".

**Done when** I can explain any decision in it for ten minutes without saying "that's how it was specified."

### Phase 3 — Backend substrate (weeks 8–16)

HTTP/1.1 and HTTP/2 mechanics, REST design, status-code semantics, idempotency, versioning, JWT and OAuth2, rate limiting — then build a small REST service with real auth and real error handling.

**PostgreSQL is the biggest gap here.** Schema design and normalisation, B-tree indexes and why a query does or doesn't use one, `EXPLAIN ANALYZE` until fluent, transactions and all four isolation levels with the anomaly each prevents, connection pooling, deadlocks. Then one NoSQL store — DynamoDB or MongoDB — and what it trades away.

Caching: cache-aside vs write-through vs write-behind, invalidation, TTL, thundering herd, hot keys in a sharded cache. Queues: Kafka or SQS — at-least-once vs exactly-once, consumer groups, partitioning, ordering, DLQs, idempotent consumers. One cloud to working depth (AWS: EC2, S3, RDS, ECS or Lambda, IAM, VPC, CloudWatch); deploy Phase 2 there, containerised.

Operational excellence: structured logging, metrics vs logs vs traces, RED and USE dashboards, alerting on symptoms not causes, runbooks, blameless postmortems. Instrument Phase 2 with Prometheus and Grafana.

### Phase 4 — Project 2, distributed (weeks 12–20)

Read first, selectively: Kleppmann's *Designing Data-Intensive Applications* chapters 5 (replication), 6 (partitioning), 7 (transactions), 8 (trouble with distributed systems), 9 (consistency and consensus). Then the Raft paper.

**Then extend Phase 2's store into a Raft-replicated key-value store** — leader election, log replication, membership changes, consensus layer separated from storage behind an explicit interface. Extending Project 1 makes the narrative stronger than starting fresh. Fallbacks if time is short: a Redis-backed distributed rate limiter, or a consistent-hashing sharded store with quorum reads and writes.

Same discipline: design doc first, alternatives argued, then **deliberate failure injection** — kill the leader mid-write, partition the network with `iptables`, restart a follower with a stale log. Document observed behaviour against the guarantee claimed for each case, **including the cases where it didn't initially hold.** Volunteering that is the strongest signal available; a flawless-looking toy consensus implementation is assumed to be untested.

### Phase 5 — Interview prep (weeks 4–24)

DS&A continuous from Phase 1; from week 16 add two timed mocks a week.

**LLD/OOD from week 12, two a week**, written as real C++ with real class definitions, not diagrams: parking lot, elevator, rate limiter, in-memory DB with transactions, logging framework (I have real opinions there), cache with pluggable eviction. The bar is not naming the pattern, it's justifying the boundaries I drew.

**HLD from week 16, one a week**, written up as if for a design review: URL shortener, rate limiter, news feed, chat, distributed job scheduler, metrics pipeline, notification service. Always the same shape — requirements and scale estimation, API, data model, architecture, deep dive on the one or two hard parts, bottlenecks and failure modes. My instinct for the hard part is better than most candidates'; three years on tail behaviour and contention is a deep-dive advantage. Use it rather than trying to sound broad.

**Behavioural:** 12–15 STAR stories from real events — the off-by-one memory read, the leak that only appeared after weeks, declining the PPO, the rule-factory refactor I initiated, disagreeing with a design decision. My weak Leadership Principles are **Ownership** and **Bias for Action**, because three years of assigned work generates few stories. Phase 6 exists to generate them.

### Phase 6 — Manufacture scope at Jio (weeks 1–24, concurrent)

Most people skip this and it changes my resume fastest. My current job can produce SDE-II evidence; it just isn't being asked to.

- **Ask my lead for a problem instead of a spec.** Verbatim, at the next one-on-one: *"For the next piece of work, can you give me the problem and let me come back with a design for you to review, instead of giving me the design?"* Low-risk for a lead to grant, and it attacks the central gap directly. If granted once, I have a design-ownership story in six weeks. **This is the highest-leverage sentence available to me and it costs nothing.**
- **Write a design document for something already built** — the session-keyed partitioning work, alternatives and trade-offs included — and circulate it. Worst case I've practised. Likely case it becomes team documentation with my name on it.
- **Make contact with the lab team.** I've never spoken to the people who test my code. Ask to sit in on a test cycle or see failure reports directly.
- **Get onto a live-site issue.** Zero production-debugging stories is conspicuous for someone whose code runs in a national network.
- **Revive the leak tool.** It's dormant. Proposing to productise it — default-on at a safe threshold, automated reporting — is a self-initiated ownership story for a few weekends.
- **Mentor the next intern or new hire.** Fills the "developing others" hole in every senior loop.
- **Consider an internal transfer** if my lead won't hand over design work after a genuine ask.

### Applications

- **Weeks 1–8:** none. Build.
- **Weeks 8–16:** 3–5 mid-tier companies I don't especially want, purely as calibration. Real loops expose gaps mocks don't.
- **Weeks 16–24:** actual targets, sequenced weakest fit to strongest so I'm most practised when it counts most.

Resume checkpoints: **month 2** honesty and tooling (send to calibration companies); **month 4** Project 1 public, Projects section moves above Skills, competitive for infrastructure roles; **month 6** Project 2 public, full target page, best-fit companies.

---

## 6. How to work with me

**Capacity.** I will claim I have 8 hours a day outside work. I don't, sustainably — that's a three-week plan ending in burnout. **Hold me to 3–4 focused hours on weekdays, 5–6 on one weekend day, one day fully off.** ~22–26 hrs/week, ~600 hours over six months, which is enough. If I have surplus energy in month three, add hours then, not in week one. If I propose the 8-hour figure again, push back again.

**Critique.** Blunt, specific, quote the line. No praise padding. When given a soft review I will ask for a harder one, so skip that round.

**My failure mode is substituting consumption for production** — courses finished, videos watched, nothing shipped. That is exactly the pattern of the last three years, and it's comfortable because consuming feels like progress and building feels exposed. **If I report a week of reading with no commit, name it.**

**I undersell by omission.** I answer the literal question rather than the one behind it. Real example: asked whether I'd dealt with failures I couldn't reproduce, I said no — then two questions later described an OOM crash that only surfaced after weeks of uptime and couldn't be reproduced locally. Ask follow-ups.

**Tone.** I respond well to being taken seriously as an engineer and badly to being managed. Explain *why* a piece of advice holds — the mechanism, the failure mode it prevents — rather than asserting it.

---

## 7. Things to ask me, because I don't know them yet

Ask rather than assume. Several would materially strengthen my material:

1. My exact promotion date. It's in my HR portal.
2. Whether eliminating the lock produced any measured delta — contention time, cycles per packet, isolated throughput change.
3. Whether the NIC hardware steering offload is live in deployed builds, or whether my change only made it possible.
4. Whether 260K × 24 holds in production or is only my test profile.
5. How many distinct leaks the instrumentation surfaced.
6. How long the OOM crashes had been occurring before my team was tasked.
7. Whether ~520K pps/core holds with all workers concurrent, or degrades under NUMA and memory-bandwidth contention.
8. Whether a realistic deployment uses all four NUMA nodes.
9. What's disclosable about the operator and deployment scale, and what isn't.

---

## 8. One paragraph, if nothing else survives

I'm a three-year software engineer at Jio writing production C on the packet-forwarding dataplane of a 5G User Plane Function using DPDK and VPP, on a three-person team, shipping into a live national carrier network with zero rollbacks. My strongest work is a session-keyed partitioning redesign that removed cross-core locking and cut NIC steering rules ~24×, enabling hardware offload — I implemented it; my lead designed it. I have unusually rigorous benchmarking habits and can explain my saturation methodology precisely, which most candidates can't. What I lack is design ownership, public artifacts, the backend substrate, distributed systems, modern profiling tools, applied OOD, and operational and cross-team experience. The plan is six months: close the toolchain gap, build and benchmark two systems I design myself, learn the backend substrate, and manufacture design scope at my current job — while compounding the systems specialisation rather than pivoting away from it. Be blunt with me, never invent a number, and ask when something doesn't line up.
