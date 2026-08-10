# SDE-II Roadmap

Abhimanyu Yadav · August 2026

## The premise, stated plainly

You asked for a roadmap built so "no one can determine that for 3 years I have done nothing." I'm not building that, for two reasons.

First, the premise is wrong. In three years you implemented a partitioning redesign that removed cross-core locking from a packet path, restructured a flow table in a way that cut a hardware rule set roughly 24× and made NIC steering offload possible, built threshold-gated instrumentation that killed a crash class nobody could reproduce locally, and shipped into a live national carrier network without a single rollback. That is not nothing. It is narrower than three years should be, which is a different problem.

Second, a roadmap designed to conceal fails at exactly the point it matters. An SDE-II loop is four to five hours of people asking "why did you choose that?" A concealment strategy survives the resume screen and collapses in round two, and it collapses in a way that costs you the company permanently rather than just the role.

What you actually have is a **design-ownership gap**. Every significant thing you built came from your lead's design. You have no self-directed artifacts, no cross-team work, no operational ownership, no applied OOD, and no exposure to Valgrind, AddressSanitizer or `perf`. This roadmap closes those gaps so that concealment becomes unnecessary rather than convincing.

## On 8 hours a day

You said you have 8 hours daily outside work. Don't spend them. Eight hours of study on top of a full engineering day is a three-week plan that ends in burnout, and burnout in month two costs you more than a slower pace ever would.

Plan for **3 to 4 focused hours on weekdays, 5 to 6 on one weekend day, one day fully off.** That's roughly 22–26 hours a week, sustained. Held for six months that's about 600 hours, which is more than enough. If you genuinely have surplus energy in month three, add hours then — not in week one.

Two rules that matter more than the content below:

- **Ship something publicly every two weeks.** A commit, a benchmark result, a write-up. Learning without an artifact leaves you exactly where you started, with knowledge you can't evidence.
- **Write before you build.** Every project below starts with a design document you wrote before any code. This is not ceremony. Design-writing is the specific muscle three years of implementing someone else's spec left undeveloped, and it's what the interview tests.

## Timeline at a glance

| Phase | Weeks | Focus |
|---|---|---|
| 0 | 1 | Integrity cleanup |
| 1 | 1–4 | Toolchain and engineering-practice gaps |
| 2 | 3–12 | Self-designed project 1: high-throughput service |
| 3 | 8–16 | Missing backend substrate |
| 4 | 12–20 | Self-designed project 2: distributed |
| 5 | 4–24 | Interview preparation, continuous |
| 6 | 1–24 | Manufacture scope inside Jio, concurrent |

Phases overlap deliberately. Projects run long and in the background; reading and drills run in the foreground.

---

## Phase 0 — Integrity cleanup (week 1, ~4 hours total)

Do this before anything else. It is the highest-value four hours in this document, because every hour spent after it is wasted if a recruiter finds a fabricated number.

- Delete the 50% CPU-reduction claim and the 20% throughput claim from your resume **and your LinkedIn**. Both are fabricated and both are currently live.
- Delete the bullet describing cache-aware optimisation, prefetching and struct reordering. That is your lead's work.
- Fix the Shiryam entry: title is *Intern*, end date is September 2022, company is *Technologies*. All three currently contradict your LinkedIn.
- Remove "Distributed Systems" from your LinkedIn top skills. You have no distributed systems experience yet. Phase 4 earns it back.
- Find your promotion date in the HR portal. You will be asked.
- Replace the ML/LangChain/RAG items with nothing. A Coursera certificate and a tutorial-level RAG project are negative signal for a systems candidate — they read as unfocused, and they invite questions you can't answer well.

**Done when:** resume and LinkedIn contain zero claims you cannot defend for ten minutes under questioning.

---

## Phase 1 — Close the toolchain and practice gaps (weeks 1–4, ~3 hrs/day)

You have three years of C in a demanding environment and you debug with GDB and print statements. That's a genuine hole, and it's also the easiest one to fill.

### Tooling (weeks 1–2)

**Valgrind and AddressSanitizer.** Learn both on code you already understand. Take any C project you have, compile with `-fsanitize=address,undefined`, and fix what it finds. Then do the same with `valgrind --leak-check=full` and `--tool=helgrind` for races. Understand *why* ASan is nearly free while Valgrind is 20–50× slower, and when each is the right choice — that reasoning is the interview answer, not the flag list.

**`perf`.** Learn `perf stat`, `perf record`, `perf report`, `perf top`. Then learn to read cache-miss and branch-miss counters, because you already work in the domain where those matter and you currently can't measure them. Generate a flame graph. Deliberately write a cache-hostile loop, measure it, fix the layout, measure again, and write down both numbers. That exercise alone gives you a concrete story about the thing your lead did and you only watched.

**Why this matters beyond the tooling:** right now, if an interviewer asks "how would you find a memory leak in a long-running service," your honest answer is "my lead added allocation wrappers." After Phase 1 it's "ASan in CI, Valgrind in staging, and threshold-gated allocation tracking in production because ASan's overhead isn't acceptable on a hot path" — which is a strong answer that also finally lets you claim the leak project properly.

### Modern C++ (weeks 2–4)

Your LinkedIn says C++. Your work is C. Close that gap or drop the claim.

Read Scott Meyers' *Effective Modern C++*, selectively — RAII and smart pointers, move semantics and why they exist, `std::` containers and their actual complexity and memory behaviour, templates to the level of writing a generic container, `std::thread`/`mutex`/`atomic` and the memory-ordering basics. Skip the exotica. You need working fluency, not standards-committee depth.

Practise by rewriting a piece of your own C in idiomatic C++ and comparing the generated code and performance. You'll form opinions, and opinions are what distinguish a senior answer from a recited one.

### Engineering practice (weeks 3–4)

The JD names coding standards, code review, source control, CI and testing. You do local peer review and hand results to your lead. That's not the same thing.

- **Testing:** learn GoogleTest properly. Write unit tests for something non-trivial. Understand test doubles, and learn what property-based testing is even if you don't adopt it.
- **Git:** if your team uses a shared trunk with informal review, learn feature branches, PRs, rebase-vs-merge and bisect on your own repos. `git bisect` in particular is a tool you'd have wanted several times already.
- **CI:** set up GitHub Actions on your Phase 2 project — build, test, ASan run, and a benchmark that fails the build on regression. That last one is unusual and it is very much your kind of thing.

### Running in the background from week 1

**DS&A, 45–60 minutes daily, non-negotiable.** You have 500+ LeetCode solved, so this is maintenance and pattern coverage, not a rebuild. Rotate: arrays and two pointers, sliding window, binary search including on answers, trees and graphs (BFS/DFS/topological sort), heaps, tries, dynamic programming, intervals, and union-find. Do them in C++ so the language becomes automatic. Once a week, do one problem out loud on a whiteboard with a timer — the bottleneck in interviews is rarely the algorithm, it's talking while thinking.

---

## Phase 2 — Self-designed project 1 (weeks 3–12, ~1.5 hrs/day plus weekend blocks)

**This is the single most important item in the roadmap.** It is the artifact that converts "implemented what I was told" into "designed and built."

### What to build

A high-throughput network service in C++ where **every design decision is yours.** Options, in rough order of fit:

1. **A TCP-based key-value cache** (Redis-subset: GET/SET/DEL/EXPIRE) with your own event loop on `epoll`, your own hash table, and your own eviction policy. Boring on the surface, ideal underneath — it's a direct backend analogue of what you already do, and the entire performance surface is yours.
2. **A layer-7 load balancer / reverse proxy** with health checking, connection pooling and multiple balancing strategies.
3. **A DPDK-based packet generator or traffic analyser** — plays to existing strength, but narrower and harder for a generalist backend interviewer to appreciate. Pick this only if you're targeting systems-specialist roles.

I'd pick option 1. It exercises concurrency, memory management, protocol parsing and benchmarking — everything you're good at — while landing in vocabulary any backend interviewer shares.

### How to do it, in order

**Week 3–4: write the design doc first, before any code.** Two to four pages covering: the problem and non-goals; your target (say, 500K ops/sec single-threaded on your laptop, p99 under 1 ms); the threading model and *why* (single-threaded event loop vs thread-per-core with SO_REUSEPORT vs a thread pool — pick one, argue against the others); the data structure and why (open addressing vs chaining, and what that costs you at high load factor); memory strategy (slab allocation? arena? why not just `malloc`?); eviction; and how you'll measure. **State your alternatives and why you rejected them.** That sentence pattern — "I chose X over Y because Z" — is what an SDE-II loop is listening for, and it's the pattern you currently cannot produce about your own work because someone else made those choices.

**Weeks 5–9: build it.** Small commits, tests as you go, CI running from day one.

**Weeks 9–11: benchmark it the way you already know how.** This is your unfair advantage — you have a real saturation methodology from VPP work, and most candidates with a toy KV store have none. Establish a baseline. Find the bottleneck with `perf`. Fix it. Measure again. Do this three or four times and record every number. Load-test with a tool you write yourself so you control the profile.

**Week 11–12: write it up.** A README with the design doc, the benchmark methodology, a table of before-and-after numbers per optimisation, and an honest "what I'd do differently" section. Publish it. This document is what you'll actually talk about in interviews.

**Done when:** you can explain any decision in it for ten minutes without saying "that's how it was specified."

---

## Phase 3 — The backend substrate you're missing (weeks 8–16, ~1.5 hrs/day)

You are a strong systems engineer with a hole where ordinary backend knowledge should be. An interviewer will find it in about four minutes. Every item below is genuinely absent from your background.

**HTTP and APIs.** HTTP/1.1 and HTTP/2 mechanics, REST design, status-code semantics, idempotency, versioning, auth (JWT, OAuth2 at a working level), rate limiting. Then build a REST service — small, but with real auth and real error handling.

**Databases — the biggest gap.** Postgres, and go deeper than CRUD. Schema design and normalisation; B-tree indexes and *why* a query does or doesn't use one; `EXPLAIN ANALYZE` until you can read it fluently; transactions and all four isolation levels with the anomaly each prevents; connection pooling; deadlocks. Then one NoSQL store — Redis you'll know from Phase 2, so add DynamoDB or MongoDB and understand what you trade away. Note how much of this is familiar: B-trees, cache locality, lock contention. You already think this way, just about packets.

**Caching.** Cache-aside vs write-through vs write-behind, invalidation, TTL strategy, the thundering-herd problem, and what a hot key does to a sharded cache.

**Message queues.** Kafka or SQS: at-least-once vs exactly-once, consumer groups, partitioning, ordering guarantees, dead-letter queues, idempotent consumers.

**One cloud, to working depth.** AWS is the pragmatic pick given your target list. EC2, S3, RDS, ECS or Lambda, IAM basics, VPC networking (which will come easily), CloudWatch. Deploy your Phase 2 project. Containerise it with Docker. Enough to not look lost; not certification.

**Operational excellence.** The JD names it and you have no story. Learn structured logging, metrics vs logs vs traces, RED and USE method dashboards, alerting on symptoms rather than causes, and what a runbook and a blameless postmortem look like. Instrument Phase 2 with Prometheus and Grafana. You already have the instinct — threshold-gated logging *is* operational thinking — you just lack the standard vocabulary.

---

## Phase 4 — Self-designed project 2, distributed (weeks 12–20, ~1.5 hrs/day)

Your largest single gap. You claim "Distributed Systems" on LinkedIn today and cannot support it. This phase earns the claim.

**Read first, selectively:** Kleppmann's *Designing Data-Intensive Applications* — chapters 5 (replication), 6 (partitioning), 7 (transactions), 8 (the trouble with distributed systems) and 9 (consistency and consensus). Then the Raft paper, which is unusually readable.

**Then build one of:**

1. **A replicated key-V store with Raft** — leader election, log replication, membership changes. Extend Phase 2's store, which makes it a stronger narrative. Hardest option and the highest payoff.
2. **A distributed rate limiter** — sliding window, Redis-backed, correct under concurrency and partial failure.
3. **A sharded KV store with consistent hashing** — rebalancing, replication, quorum reads and writes.

Option 1 if the time holds. Whichever you choose, do the same thing that makes Phase 2 work: design doc first, alternatives argued, failure modes tested deliberately (kill the leader mid-write; partition the network with `iptables`; verify what happens), results written up.

Between them, Phases 2 and 4 give you two systems you designed end to end. That is what a hiring manager is looking for and cannot currently find.

---

## Phase 5 — Interview preparation (weeks 4–24, continuous)

**DS&A** — already running from Phase 1. From week 16, add two timed mock sessions a week under real constraints.

**LLD and OOD.** Amazon has a dedicated OOD round and you'd fail it today. Your pattern knowledge is theoretical — you listed Singleton, Factory, Observer, Adapter, Iterator, Bridge, SOLID, DRY from a YouTube playlist, with no applied use. Fix that by *writing* designs, not watching them: a parking lot, an elevator system, a rate limiter, an in-memory database with transactions, a logging framework (which you have real opinions about), a cache with pluggable eviction. In C++, with real class definitions and real code, not just diagrams. Two a week from week 12. The bar isn't naming the pattern, it's justifying the boundaries you drew.

**HLD.** From week 16, one system design a week, written up as if for a design review: URL shortener, rate limiter, news feed, chat system, distributed job scheduler, metrics pipeline, notification service. Always in the same shape: requirements and scale estimation, API, data model, high-level architecture, then a deep dive on the one or two hard parts, then bottlenecks and failure modes. Your instinct for the hard part is better than most candidates' — you've spent three years on tail behaviour and contention. Use that as your deep-dive advantage rather than trying to sound broad.

**Behavioural.** Amazon's Leadership Principles round is real and half of candidates underprepare it. Write out 12–15 STAR stories from actual events: the offset-by-one memory read; the leak that only appeared after weeks; refusing the PPO; the rule-factory refactor you initiated yourself; disagreeing with a design decision. Your honest weakness here is "Ownership" and "Bias for Action" — three years of assigned work generates few stories. Phase 6 exists to generate them.

---

## Phase 6 — Manufacture scope inside Jio (weeks 1–24, concurrent)

This is the phase most people skip, and it's the one that changes your resume fastest. Your current job can produce SDE-II evidence; it just isn't being asked to.

**Ask your lead for a problem instead of a spec.** Verbatim, at your next one-on-one: *"For the next piece of work, can you give me the problem and let me come back with a design for you to review, instead of giving me the design?"* This is a low-risk request for a lead to grant and it directly attacks your central gap. If granted once, you have a design-ownership story in six weeks.

**Write a design document for something already built.** Nothing is stopping you from documenting the session-keyed partitioning design, including the alternatives and their trade-offs, and circulating it. Worst case you've practised design writing. Likely case it becomes team documentation with your name on it.

**Make contact with the lab team.** You've never spoken to the people who test your code. Ask to sit in on a test cycle or to see their failure reports directly. That's cross-team work, it's operational exposure, and it makes your existing bullets defensible in more depth.

**Get onto a live-site issue.** Tell your lead you want to be involved the next time a deployed site reports a problem. Right now you have zero production-debugging stories, which is a conspicuous absence for someone whose code runs in a national network.

**Revive the leak tool.** It's dormant. Proposing to productise it — turning it on by default at a safe threshold, adding an automated report — is a self-initiated ownership story that costs you a few weekends.

**Mentor the next intern or new hire.** Small, cheap, and it fills the "developing others" hole that appears in every senior loop.

**Optional but high-leverage: consider an internal transfer.** If your lead won't hand over design work after a genuine ask, a different Jio team is a lower-risk move than an external jump and may reset your scope faster.

---

## What to apply to, and when

**Do not apply in month one.** You'd burn your best-fit companies on an unready loop, and most have a 6–12 month cooldown.

- **Weeks 1–8:** cleanup and build. Zero applications.
- **Weeks 8–16:** apply to 3–5 mid-tier companies you don't especially want, purely as calibration. Real loops expose gaps that mocks don't.
- **Weeks 16–24:** apply broadly to your actual targets, with two projects shipped and written up.

Sequence within the target list from weakest fit to strongest, so you're most practised when it counts most.

**Where you're strongest:** companies where systems and performance depth is the point — infrastructure teams, networking and CDN companies, database and streaming teams, HFT and low-latency trading (where your DPDK background is directly relevant and unusually valuable), and infra orgs inside the large product companies. Your background is genuinely differentiated there, in a way it is not for a generic CRUD-service role. Aim at the roles where three years of C on a packet dataplane is an asset rather than something to explain away.

---

## The honest summary

Six months at a sustainable pace gets you: no fabricated claims anywhere, two self-designed and benchmarked systems with public write-ups, the standard backend substrate you currently lack, competence with the tools a serious C++ engineer is expected to use, applied OOD rather than recited patterns, and — if Phase 6 works — at least one design you owned at work.

At that point you don't need a narrative that hides three years. You have one that explains them: deep specialisation in a narrow domain, followed by deliberate broadening. That's a story a hiring manager finds credible, because it's true.

The failure mode to watch for is not lack of ability. It's substituting consumption for production — courses finished, videos watched, nothing shipped. Three years of assigned work makes that failure mode comfortable, because consuming feels like progress and building feels exposed. Ship the artifacts. They're the only part of this that a stranger can verify.
