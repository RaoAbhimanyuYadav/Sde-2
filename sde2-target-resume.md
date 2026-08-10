# The SDE-II Resume — Target State

Abhimanyu Yadav · written 2 August 2026 · describes the page as it should read around **February 2027**, after the six months in `sde2-roadmap.md`.

---

## Read this before you read the resume

This document contains a resume for a person you are not yet. That makes it useful and dangerous in equal measure, so two rules govern it.

**Rule 1 — every unearned number is a `‹placeholder›`, never a plausible figure.** I have deliberately not written "raised throughput from 180K to 640K ops/sec." If I had, you would have a fill-in-the-blank fabrication kit and a strong temptation to keep my numbers because they sound good. Every `‹...›` below is a measurement you will personally produce and be able to reproduce on demand.

**Rule 2 — no bullet goes on the live resume until its unlock condition is met.** Each new line carries one. Most unlock conditions are the same shape: *a public URL exists.* That is intentional. The whole failure mode of your last three years was consumption without artifacts, and a resume bullet that points at a real repository cannot be faked into existence.

The single structural change from today's resume is that **Projects moves above Skills, and becomes the second thing a reader sees after Experience.** Right now Projects is the weakest block on your page. In the target state it carries the entire design-ownership claim — the thing your current resume cannot evidence at all — and it is therefore the reason the page works.

---

## The target resume

### Header

> **Abhimanyu Yadav**
> SOFTWARE DEVELOPMENT ENGINEER · SYSTEMS & BACKEND
> Gurugram, India | +91 76651 05149 | raoyadavabhi@gmail.com
> linkedin.com/in/rao-abhimanyu-yadav | github.com/RaoAbhimanyuYadav

The subtitle changes from "SYSTEMS & PERFORMANCE" to "SYSTEMS & BACKEND". That single word is the whole repositioning: it says the systems depth is still the differentiator, and the backend breadth is no longer missing. Do not change it until Phase 3 is genuinely done, because it is a claim.

### Summary

> Software engineer with 3+ years of production C on the packet-forwarding dataplane of a 5G core network — ~520K packets/sec per worker core against a 100 GbE line rate — now applying the same measurement discipline to backend systems. Designed and built two services end to end in C++: a TCP key-value cache sustaining ‹X›K ops/sec at a p99 of ‹Y› ms, and a Raft-replicated store verified under leader failure and network partition. Depth in multi-core concurrency, memory behaviour, profiling and partition design.

**Why this shape.** Sentence one keeps your scarce asset in the first line, where it belongs. Sentence two is the sentence you cannot write today: *designed and built, end to end, two of them.* Sentence three is the skills spine. Notice the summary no longer needs the phrase "zero rollbacks" — that was doing heavy lifting on the current version because there was little else to put there. In the target state it demotes to a bullet.

*Unlock condition:* both project READMEs public, with benchmark tables. Until then, keep the current Version 1 or Version 2 summary from `resume-latex/resume.tex`.

---

### Experience

**Software Development Engineer — Data Plane Stack** · Jio Platforms Limited · Gurugram · Jun 2023 – Present
*5G User Plane Function dataplane in C, DPDK and VPP. 4 NUMA nodes × 9 cores; 6–8 packet-processing workers per node at ~520K packets/sec each, against a 100 GbE line rate. Two-engineer team. Promoted from Graduate Engineer Trainee, ‹Mon Year›.*

**Bullet 1 — the one that changes everything**

> **Designed** ‹feature› from a problem statement rather than a specification — authored the design document, argued the rejected alternatives, and carried it through lead review, implementation and site canary.

*Unlock condition:* Phase 6. You ask your lead, verbatim, *"can you give me the problem and let me come back with a design for you to review?"*, and the design you write is reviewed and accepted. The bullet becomes true the moment the design doc exists and has been reviewed — not when the feature ships.

*Why it goes first.* This is the highest-value line on the entire page, above anything from either side project, because it is design ownership **inside a production system with real consequences**. A hiring manager discounts side-project design decisions somewhat — no deadline, no legacy code, no colleagues to convince. They do not discount this. If you get exactly one thing from Phase 6, get this.

*If you don't get it:* say so honestly and let Projects carry design ownership alone. Do not write this bullet about work that was specified for you. That is the exact error we removed from your current resume.

**Bullet 2 — unchanged from today**

> **Implemented** a session-keyed partitioning redesign that pins all of a subscriber's 4G and 5G traffic to a single core, replacing flow-based distribution that split one session across cores and forced locking on shared session state — removing the lock from the packet path.

Still L2, still "Implemented", still true. Do not upgrade this verb in six months because the rest of the page got stronger.

**Bullet 3 — unchanged from today**

> **Restructured** a flat flow table into a two-level session→flow index (**260K** sessions × ~**24** flows at test scale), cutting NIC steering rules ~**24×** — enough to fit them inside the card's memory budget and move packet-to-core steering out of software entirely.

**Bullet 4 — extended by Phase 6**

> **Productised** memory-leak instrumentation from an on-demand debugging tool into a default-on capability at a safe threshold with automated reporting, having originally built its logging layer to root-cause an out-of-memory crash that surfaced only after weeks of uptime and could not be reproduced locally.

*Unlock condition:* Phase 6. You propose the productisation, it is accepted, and it ships. The tool is currently dormant, which is what makes this available — you are not asking for new scope, you are offering to finish something.

*What changed and why it matters.* Today's bullet is "Built the logging and reporting layer of…" — accurate, and unmistakably a component contribution. The target bullet leads with a self-initiated verb. You are no longer the person who built a piece of someone's tool; you are the person who noticed a capability was rotting and did something about it. That is an Ownership story, and Ownership is one of the two Leadership Principles where you currently have nothing (`sde2-roadmap.md`, Phase 5).

**Bullet 5 — unchanged from today**

> **Benchmarked** optimisation work to core saturation (VPP vectors/call = **256**) at **260K** sessions and **713**-byte packets, contributing to a two-engineer effort that raised per-core throughput **2.3×**, from **230K** to **530K** vector rate.

The attribution phrase "contributing to a two-engineer effort" stays. Permanently. It is not a hedge, it is the thing that makes the rest of your numbers trustworthy.

**Bullet 6 — cross-team and operational, if Phase 6 delivers it**

> **Partnered** directly with the validation team through ‹N› release cycles and joined live-site issue triage, replacing a lead-mediated handoff with direct ownership of failure reports on code I wrote.

*Unlock condition:* Phase 6. You have actually sat in on a test cycle and actually been in the loop on a deployed-site problem. Both, not one.

*Placement warning.* Six Jio bullets plus two projects will not fit on one page. Treat this as a swap, not an addition: it replaces Bullet 5 for backend and infrastructure roles, and Bullet 1 has priority over it always. Ordered by value: 1 > 3 > 2 > 4 > 6 > 5.

**Dropped from today's page:** the GDB debugging bullet ("Debugged silent packet drops… memory read offset by one position… no change rolled back in three years"). Not because it stopped being true, but because in the target state Projects carries a stronger and more current debugging-and-profiling story, and the zero-rollback fact survives as a clause elsewhere. Keep the off-by-one story — it is a good STAR answer. It just no longer earns a line.

**Shiryam Technologies** — delete the entry entirely. It was compressed to one line in the current version specifically so it could be removed once Projects had something real in it. That condition is now met.

---

### Projects

This section is the reason the resume works. It moves **above** Skills.

**‹Name› — high-throughput TCP key-value cache in C++** · ‹source› | ‹design doc› · ‹Mon Year›

> **Designed and built** a single-binary key-value cache with its own `epoll` event loop, open-addressed hash table, slab allocator and ‹eviction policy›; the design document, written before any code, argues thread-per-core with `SO_REUSEPORT` against a single event loop and a thread pool, and states why the rejected options lose.

> **Raised** throughput from ‹A›K to ‹B›K ops/sec across ‹N› profiling rounds with `perf` and AddressSanitizer while holding p99 latency at ‹C› ms under ‹D› concurrent connections — per-round methodology and results published in the README, with CI failing the build on a ‹E›% benchmark regression.

*Unlock condition:* Phase 2 complete. Repository public, design doc committed **with a commit date preceding the first implementation commit** — that ordering is itself evidence and someone will check it — benchmark table in the README, CI badge green.

*What an interviewer will actually do with this.* They will not run your cache. They will pick one decision from the design doc and ask why. The benchmark regression gate in CI is the detail most likely to earn a genuine reaction, because almost nobody does it and it signals that you think about performance as a property to be defended rather than a number to be reached once.

**‹Name› — Raft-replicated key-value store in C++** · ‹source› | ‹design doc› · ‹Mon Year›

> **Extended** the cache into a ‹3›-node replicated store implementing leader election, log replication and membership changes from the Raft paper, with the consensus layer separated from storage behind an explicit interface.

> **Verified** behaviour under deliberate failure injection — leader killed mid-write, network partitioned with `iptables`, follower restarted with a stale log — documenting observed behaviour against the guarantee claimed for each case, including the two cases where it did not initially hold.

*Unlock condition:* Phase 4 complete. Public repository, failure-injection results written up.

*Why "including the two cases where it did not initially hold" is in the bullet.* Because it will be true, and because volunteering it is the strongest single signal on the page. Any experienced engineer knows a first Raft implementation has bugs. A candidate who says so before being asked is trusted about everything else; a candidate who presents a flawless toy consensus implementation is assumed to have not tested it. Adjust the number, keep the clause.

*This is also what earns back "Distributed Systems"* — the LinkedIn skill you are currently claiming without support and must remove in Phase 0. Do not re-add it to LinkedIn until this repository is public.

---

### Skills

Every line below has a Phase that earns it. Nothing here is aspirational.

**Languages** — C (primary, 4 yrs production) · C++17 · Python · Bash · SQL

**Systems & Performance** — DPDK · VPP · multi-core concurrency · NUMA-aware core affinity · kernel-bypass networking · elimination of shared mutable state · memory management and slab allocation · cache locality · throughput benchmarking and saturation analysis

**Profiling & Debugging** — `perf` (flame graphs, cache and branch counters) · AddressSanitizer · UBSan · Valgrind (memcheck, helgrind) · GDB · GoogleTest *(Phase 1)*

**Backend & Data** — REST/HTTP · JWT and OAuth2 · PostgreSQL (index design, `EXPLAIN ANALYZE`, isolation levels) · Redis · Kafka · Docker · AWS (EC2, S3, RDS, ECS, IAM, VPC) · GitHub Actions CI *(Phase 3)*

**Distributed Systems** — Raft consensus · replication · partitioning and consistent hashing · quorum reads and writes · failure injection *(Phase 4)*

**Operations** — structured logging · Prometheus · Grafana · RED and USE dashboards · runbooks · blameless postmortems *(Phase 3)*

**Deleted:** the "Working familiarity — React · Django · REST APIs" line. In the target state it is strictly harmful. Today it is honest ballast in a thin skills block; once you have a real Backend & Data line, a four-year-stale frontend footnote only muddies the positioning. If a JD specifically asks for React, mention it in the cover note, not the resume.

**Note on the C++ claim.** Today the guidance is: keep C++ as a language, never write "C/C++", never put it in the summary. After Phase 1 and two shipped C++ systems, that restriction lifts — you will have written more C++ than most people claiming it. `C++17` with a version number is a stronger and more specific claim than `C/C++`, and it invites the interview you will by then be able to pass.

---

### Education

> **B.Tech**, Electronics and Communication Engineering — National Institute of Technology, Hamirpur (CGPA **8.74**/10) · 2019 – 2023

---

### Achievements — delete this section

Today it holds "GATE qualified, score 560 · Solved 500+ LeetCode problems". Both go.

GATE signals PSU and M.Tech intent to a product-company recruiter, which is the opposite of your positioning, and it was already flagged as mildly counterproductive. LeetCode volume is a fresher signal; at nearly four years with two shipped systems, quoting a problem count reads as though the systems were not enough. The space is better spent on Projects.

Keep both facts for conversation. Neither earns a line.

---

## What this page claims that today's page cannot

| | Today (Aug 2026) | Target (Feb 2027) |
|---|---|---|
| Design ownership | none, anywhere | one at work, two in public repositories |
| Public artifacts | a tutorial follow-along and a 2023 college project | two designed, benchmarked, documented systems |
| Profiling | GDB and print statements | `perf`, ASan, UBSan, Valgrind, with numbers |
| Backend substrate | absent | HTTP, Postgres, Redis, Kafka, Docker, AWS |
| Distributed systems | claimed on LinkedIn, unsupported | earned, with failure-injection evidence |
| Operational story | none | instrumented service, dashboards, runbook |
| Cross-team work | everything routes through the lead | direct validation-team contact, live-site triage |
| Self-initiated work | one readability refactor in three years | a productised tool, two projects, one design ask |

---

## Projected score

`resume-rewrite-pack.md` scored the current resume **61/100** against generalist backend SDE-II at a top-tier India product company, and ~78 against a systems or performance role. Same rubric, applied to the target page, assuming the artifacts are real:

| Dimension | Today | Target | Why not higher |
|---|---|---|---|
| Honesty and defensibility | 19/20 | 20/20 | — |
| Clarity of positioning | 13/15 | 14/15 | "systems engineer moving toward backend" is coherent but still needs one sentence of explanation |
| Evidence of impact | 12/20 | 16/20 | Project numbers are self-generated on your own hardware. Real, but discounted against production impact — correctly. |
| Scope and ownership | 6/20 | 15/20 | Two designed systems and one design at work is a large move. You still will not have operated a service you own at scale, or led anyone. |
| Relevance to target JD | 7/15 | 13/15 | The substrate is covered. Breadth of production exposure is still one domain. |
| Formatting and readability | 4/10 | 9/10 | Already fixed in the current LaTeX rebuild. |
| **Total** | **61** | **87** | |

Against systems, infrastructure, networking and low-latency roles: roughly **92**.

**Read the 87 honestly.** It is not 100, and the missing 13 points are not wording. They are two specific things six months of side projects cannot buy: operating a production service you own, and influencing engineers outside your immediate team. Both need either a scope change at Jio well beyond Phase 6, or the next job. **87 is comfortably enough to get the next job**, which is the point — the target resume is not the finish line, it is the thing that clears the bar.

---

## Staged checkpoints — what is live when

Do not wait until February to update the page. Each checkpoint is a real, sendable resume.

**Month 2 (≈ Oct 2026) — the honesty and tooling checkpoint.** Phase 0 done, Phase 1 done. Zero unsupported claims anywhere including LinkedIn, promotion date filled in, the Profiling & Debugging skills line added and defensible. Projects still weak. Bullets: current five, unchanged. **This is the version you send to the 3–5 calibration companies in weeks 8–16.** Estimated 66/100 — the gain is entirely in formatting and honesty, and that is fine; its job is to expose gaps in real loops, not to win.

**Month 4 (≈ Dec 2026) — the design-ownership checkpoint.** Project 1 public with benchmarks. Projects moves above Skills. Backend & Data skills line added. Shiryam deleted. Summary switches to the target version, with the Raft clause removed and only the cache quoted. If Phase 6 has landed, Jio Bullet 1 appears here. Estimated 79/100. **A genuinely competitive resume for systems and infrastructure roles — start applying to real targets you rate as good-but-not-best.**

**Month 6 (≈ Feb 2027) — the full target page.** Project 2 public. Distributed Systems line added, and re-added to LinkedIn. Achievements deleted. All available Phase 6 bullets in. Estimated 87/100. **Your best-fit companies get this one.**

The reason for staging it this way is that the sequencing in the roadmap already tells you to apply weakest-fit-first (`sde2-roadmap.md`, "What to apply to, and when"). Your resume should improve on the same curve your interview performance does, so that your strongest page arrives at the companies you most want at the moment you are most practised.

---

## Six ways this goes wrong

**1. You use the target resume before you earn it.** The placeholders make this hard on purpose. If you find yourself estimating a number rather than reading it off a benchmark run, stop — that is the precise moment the 50% CPU claim was born three years ago, and the lesson from that episode is worth repeating: **the truth was larger than the fabrication.** You wrote 20% when the real figure was 130%. Inventing numbers made you understate your own team's work by a factor of six, because you were not looking at the real ones.

**2. You build both projects and write up neither.** An unwritten project is worth close to zero on a resume and close to zero in an interview, because what gets tested is your reasoning, and the write-up *is* the reasoning made checkable. Budget the weeks 11–12 and the Phase 4 equivalent as real work, not as an epilogue.

**3. You pick a project that is impressive to you and illegible to the interviewer.** A DPDK traffic analyser is more technically interesting than a key-value cache and a worse choice for this purpose, because half your target interviewers cannot evaluate it. Option 1 in the roadmap was chosen for shared vocabulary, not for difficulty.

**4. You skip Phase 6 because it is socially uncomfortable.** Asking your lead for a problem instead of a spec is one sentence, and it is the highest-leverage sentence available to you — it produces the single most valuable bullet on the target page, in a production context no side project can match, at zero cost. Side projects are the fallback for this, not the substitute.

**5. You let the systems identity go.** Every phase here adds backend breadth, and the temptation at month five will be to lead with it and let DPDK, VPP and packet processing slide down the page. Do not. The reason this resume is worth 87 rather than 70 is that it is a systems engineer who also does backend, which is scarce, rather than a backend engineer with three years of unrelated experience, which is not.

**6. You treat 87 as the ceiling.** It is the score that gets you into the room. The two dimensions still capped — operational ownership and cross-team influence — are exactly what SDE-II to SDE-III turns on. Start thinking about them in the first six months of the next job, not in year three.

---

## One thing to do this week

None of the above happens without Phase 0, and Phase 0 is about four hours: delete the 50% and 20% claims from your resume **and LinkedIn**, delete the misattributed cache-optimisation bullet, fix the Shiryam title, end date and company name, remove "Distributed Systems" from your LinkedIn skills, and look up your promotion date.

Everything in this document is worthless while a recruiter can find a fabricated number on your public profile. That is not a moral point, it is a sequencing one — four hours of cleanup protects the six months of work that follows it.
