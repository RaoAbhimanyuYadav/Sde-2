# Career Evidence Bank — Abhimanyu Yadav

Compiled 1 August 2026, from a structured evidence interview.
Target: SDE-II / backend SDE at top-tier India product companies.

---

## How to use this document

Every entry is tagged with an **ownership level**, using the buckets you defined:

- **L1 — Mine.** Designed and implemented it; can defend every decision.
- **L2 — Implemented, not designed.** Someone else specified the approach; you built, tested and shipped it.
- **L3 — Not mine.** A colleague did this; you reviewed, tested, or learned from it.

Never write a resume bullet whose verb claims a level above the tag. L1 takes *designed, architected, drove*. L2 takes *implemented, built, migrated, validated, shipped*. L3 takes nothing at all.

Numbers are marked **[stated]** if you gave them to me directly, **[derived]** if I calculated them from your figures, or **[unverified]** if you need to check before using. Nothing in this document is invented. Two figures that *were* invented are quarantined in Section 7.

---

## 1. System context

Reusable background for any bullet or interview answer.

| Fact | Value | Source |
|---|---|---|
| System | 5G User Plane Function (UPF) — the packet-forwarding dataplane of a 5G core network | stated |
| Stack | C, DPDK, VPP | stated |
| Server topology | 4 NUMA nodes, 9 cores each | stated |
| Core allocation per NUMA node | 1 main VPP core, 6–8 packet-processing workers, 2 reserved for lawful interception + logging | stated |
| Throughput per worker core | ~520,000 packets/sec (5.2×10⁵) | stated |
| Hardware ceiling | 100 GbE NIC — becomes the bottleneck before cores do | stated |
| Test packet size | 713 bytes + headers | stated |
| Standard test scale | 260K concurrent sessions × 24 flows/session ≈ 6.24M flows | stated |
| Saturation metric | VPP vectors/call reaching 256 = core maxed out | stated |
| Team | 3 people: you, one peer at your level, one lead (who also leads a second team of 3) | stated |
| Release path | local test → simulated traffic → lab team → 1–2 site canary → separate team owns full rollout | stated |
| Release cycle | 3–4 months | stated |
| Deployment | Reaches live sites in the operator's production network | stated |

**Full-system throughput [derived — VERIFY BEFORE USING]:**
32 worker cores (4 NUMA × 8) × 520K pps ≈ **16.6M packets/sec ≈ 101 Gbps** at ~760-byte packets.

This lands almost exactly on your stated 100 GbE ceiling, which suggests the figures are internally consistent. Two things to check before you say it in a room: whether per-core rate holds when all workers run concurrently (memory-bandwidth and NUMA contention usually cost something), and whether a realistic deployment actually uses all four NUMA nodes.

**Plain-English translation for non-telecom interviewers:**
> "A multi-core packet-forwarding service that classifies and forwards traffic for hundreds of thousands of concurrent user sessions, running on dedicated cores with a kernel-bypass networking stack, tuned until the network card rather than the CPU is the limiting factor."

---

## 2. Primary evidence — session-keyed partitioning redesign

**Ownership: L2** — design specified by lead (hash key, hardware rule budget); implementation, internal data structure decisions, and validation yours.

This is your strongest piece of work. **On your current resume it is split across two separate bullets, which makes both halves look like tweaks.** It is one project and should be written as one.

### The problem
4G traffic was distributed across cores by NIC RSS hashing plus modulo of core count; 5G traffic by modulo alone. Neither key was session-aware, so packets belonging to the same subscriber could land on different cores. Shared session state then had to be protected by locks, and lookups ran against a single flat global flow table.

### The change
Re-key the distribution hash from **flow identity (src/dst)** to **session identity (the subscriber)**. All of a user's traffic — 4G and 5G — pins to one core. Cross-core shared state disappears, and with it the lock. The flat global flow table becomes a two-level structure: sessions at the top, each holding its own flow list, hash-indexed.

### What it bought
- **Lock eliminated** on the session state path — no more cross-core contention.
- **Search space collapsed by an order of magnitude.** At test scale, one lookup across ~6.24M flows becomes a lookup across 260K sessions plus ~24 flows within one. [derived from stated test config]
- **Hardware offload became possible.** Steering rules dropped from one-per-flow to one-per-session — a **~24× reduction** [derived] — which brought the rule set inside the NIC's limited memory and operation budget. Packet-to-core steering moved from software into hardware, removing the classification step from the hot path entirely.

### Honest framing of the offload
Your original goal was reducing hash-search time. The offload opportunity emerged from the result. **Say it that way.** Recognising a second-order win is a senior trait; claiming you planned it from the start is exactly the kind of embellishment that costs you elsewhere.

### What was yours vs your lead's
| Decision | Owner |
|---|---|
| Field the hash key is built from | Lead |
| NIC memory budget / which rules fit in hardware | Lead |
| Flow storage and indexing within a session | You |
| Implementation, benchmarking, validation | You |
| Session→core mapping (hash modulo) | Follows from the design |

### Language to use
> Implemented a session-keyed partitioning redesign in a production 5G dataplane, replacing flow-keyed core distribution so all of a subscriber's traffic pins to a single core — eliminating cross-core locking on shared session state. Restructured a flat ~6.24M-entry flow table into a two-level session→flow index, cutting NIC steering rules ~24× and bringing them within hardware capacity, which moved packet-to-core steering out of software entirely.

### Do not say
- ~~"Designed"~~ — your lead specified the key and the rule budget.
- ~~"Drove the migration"~~ — there was no live migration. The process restarts and repopulates from zero. Say *redesign*, not *migration*. An interviewer hearing "migration" will ask about dual-write, cutover and backfill, and the true answer will make the word look inflated.

### Expect to be drilled on
Why session rather than flow as the partition key. What happens to a disproportionately heavy session (your answer: production runs with enough headroom between peak and normal that core overload doesn't occur — know this, it's a real answer but it is a *capacity* answer, not an *algorithmic* one). Why a hash-indexed list inside the session rather than a tree or a second hash table. What the NIC's actual rule capacity was and how it was measured — **this one is your lead's work, so say so before they catch it.**

**Transferable framing:** this is partition-key selection, cardinality reduction, and eliminating shared mutable state across workers. It maps directly onto sharding, consistent hashing, and partition design in any distributed backend. Practise telling it in those words with zero telecom vocabulary.

---

## 3. Primary evidence — memory-leak detection tooling

**Ownership: L2, minor share** — lead designed it and built the allocation/deallocation wrappers; you built the logging and reporting layer.

### The problem
UPF instances crashed after **weeks of continuous uptime** with out-of-memory. Leaks were small, scenario-dependent and intermittent, so they only became fatal over long runtimes. **Not reproducible locally** — the failure needs weeks of runtime in a deployed environment. Team was tasked with finding the cause.

### The solution
Instrumentation that stays **dormant by default and only begins tracing allocations once a configured threshold is crossed** — deliberate overhead control, so you don't pay for observability in a latency-sensitive packet path until there's reason to. Your layer emits **function name, file path, and bytes allocated/deallocated**, enough to localise a leak without capturing full stack traces. The testing team runs the instrumented build and returns logs for analysis.

### The outcome
Root cause: **timer-based expiry paths that never released their memory.** Found within **1–2 months** of the team being tasked. **No memory-related crash logs since.** The tool remains available and can be enabled on demand for new code.

### Language to use
> Built the logging and reporting layer of memory-leak instrumentation used to diagnose an out-of-memory crash that only surfaced after weeks of continuous uptime and could not be reproduced locally. Threshold-gated tracing kept it dormant until triggered, avoiding overhead on the packet path. Root cause — timer-based expiry paths not releasing memory — was identified within two months; the crash class has not recurred.

### Do not say
- ~~"Owned the design and implementation"~~ — your lead designed it and built the major part.
- ~~"root-cause analysis of production issues"~~ as a general claim — see Section 6.

**Note on how you answered this:** you initially told me you had no experience with failures you couldn't reproduce, then described exactly that two questions later. You were answering the literal question ("did you attach a debugger to a live site?") rather than the question behind it ("have you dealt with problems you couldn't reproduce?"). **Watch for this in interviews — it costs you credit you have actually earned.**

---

## 4. Supporting evidence — measurement and benchmarking

**Ownership: L1** for the practice of measuring; the performance gains themselves are team-wide.

You can explain your measurement methodology, which most candidates cannot. When asked "how did you know it got faster," the median answer is "we ran a benchmark." Yours:

- Throughput measured as **VPP vector rate**, read from `show runtime`.
- A core is saturated when **vectors/call reaches 256**; you drive offered packet rate up until it does.
- Test profile: 260K sessions, 24 flows each, 713-byte packets plus headers.
- Cores are pinned **within a single NUMA node** for local memory access.
- You control worker count and the core→task assignment.

**Team-level result [stated]:** per-core vector rate rose from **2.3×10⁵ to 5.3×10⁵ — a 2.3× improvement (+130%)** over the period you've been on the team.

**Critical attribution note.** That 2.3× includes your lead's work: struct member reordering for alignment, cache-miss reduction, prefetching, streamlined code paths. Those are **L3 — not yours.** They are currently claimed on your resume, and they must come off.

### Honest construction
> Contributed to a two-engineer effort that raised per-core packet throughput 2.3× (2.3×10⁵ → 5.3×10⁵ VPP vector rate); personally implemented the session-keyed partitioning and per-session flow indexing.

Nobody expects a three-person team's gains to belong to one person. Everyone expects you to know which parts were yours.

---

## 5. Supporting evidence — smaller but genuine

**Debugging your own changes (L1).** During refactors: crashes, silent packet drops, misdistribution to a single core, byte-shift errors when parsing packets. Method: logging, print instrumentation, GDB breakpoints, step-through. Best concrete example: silent packet drops with no crash and no diagnostic output, root-caused via GDB to memory being read **one position off** from the intended offset.
*Frame as:* pre-ship debugging of your own work. It is table stakes, not a differentiator. Keep it to one line at most.

**Rule-factory refactor (L1 — your only self-initiated work).** Rewrote a rule-construction module that built rules from provided inputs, because you found the existing code hard to follow. Honest framing: *"Rewrote a rule-construction module I found difficult to follow."* Do not inflate it into a maintainability initiative.

**Core and NUMA allocation (L1 within constraints).** You decide how many worker cores to use and which core does which task, keeping cores on the same NUMA node for local memory access.

**Zero rollbacks.** No change of yours has ever been reverted at a test site. Everything you've shipped passed lab validation and canary into a live carrier network. Small, true, and currently nowhere on your resume.

**Code review.** You review your peer's code locally.

**Presenting results.** You present combined results from you and your peer to your lead.

---

## 6. Progression, recognition and earlier roles

**Title progression.** Graduate Engineer Trainee → **"Manager, Software Design and Development"** (Reliance/Jio grade band), functional designation **Data Plane Stack Developer**. Roughly one year ago; **exact date unknown — look it up in your HR portal.** No scope change accompanied it, only the standard annual increment.

*Read:* a grade progression, not a merit promotion. Worth **one line** on the resume so three years reads as movement rather than stasis. Not an achievement bullet.

*Warning:* **do not put "Manager" alone on a resume aimed at SDE-II.** Recruiters unfamiliar with Reliance's grade structure will read you as a people manager, screen you for the wrong role, then find you manage nobody. Lead with the functional title; show the grade as context if at all.

**Performance rating.** A* — top of five bands — for all three years. **However: ~80% of your L1 manager's team receives it.** It is the default outcome, not a distinction.

*Read:* **leave it off the resume.** "Top rating three years running" is literally true and materially misleading; one question from an ex-Reliance interviewer exposes it. If asked directly, state it **including the 80%** — volunteering the qualifier is what makes your other claims trustworthy.

**Shiryam Technologies** — paid summer internship, **14 June – 14 September 2022**, while a third-year B.Tech student. Frontend work on a two-sided job portal (seekers and hirers); homepage and minor features shipped to real users. Stack: HTML, CSS, JavaScript, React, Redux, Saga, Material UI, Git. **PPO offered; declined** to stay eligible for campus placements.

*Read:* the PPO is the only part with signal. Compress to one line or cut. Three errors currently live on your resume: wrong title ("Software Engineer" — it was an internship), wrong end date (Aug, should be September), wrong company name ("Technology" → "Technologies"). **Fix on LinkedIn too, whether or not the entry survives.**

**Education.** B.Tech Electronics & Communication, NIT Hamirpur, July 2019 – May 2023, CGPA 8.74. GATE 2025 qualified, score 560 — irrelevant for product-company applications; it signals PSU/M.Tech intent.

**Timetable generator** — college project, Oct 2022 – Feb 2023. Django + DRF backend, React frontend, JWT auth. Stack you no longer use, four years stale.

---

## 7. Quarantine — remove immediately

These are on your live resume and public LinkedIn **right now**.

| Claim | Status | Action |
|---|---|---|
| "reducing **CPU utilization by up to 50%**" | **Fabricated** — your words: "just random added" | Delete from resume and LinkedIn this week |
| "increasing **packet throughput by 20%**" | **Fabricated** — also invented; the real team figure is 130% | Delete; replace with the attributed 2.3× |
| "Optimized the packet processing pipeline through efficient memory management, cache-aware optimizations, prefetching, and streamlined code paths" | **Not your work** — your lead's | Delete entirely |
| "**Designed** a session-affinity hashing mechanism" | Verb overclaims — design was your lead's | Change to *implemented* |
| "**Drove the migration**" | Verb overclaims; also not a migration | Change to *implemented a redesign* |
| "**Owned the design and implementation** of a memory leak detection and logging framework" | Overclaims — you built the logging layer | Change to *built the logging and reporting layer of* |
| "simplifying root-cause analysis of **production issues**" | Overstates — you debug your own pre-ship changes | Reframe around the OOM instrumentation, which is the true version |
| "Distributed Systems" as LinkedIn top skill / summary | **Unsupported** — your work is multi-core single-node | Remove |
| Listed skills: Docker, CI/CD, SDN, DBMS, MySQL, REST API, Next, Node, Firebase, Tailwind, Bootstrap, Material UI | No supporting evidence anywhere | Cut to what you'd defend |

**Why this section exists.** A fabricated metric survives the recruiter screen and fails in the interview, at the moment the cost is highest. An attribution error is worse: it's a character finding, and it's checkable — your lead and your peer are reachable through the same network you're recruiting into, and the Indian dataplane community is small.

**The instructive part:** the truth was *larger* than the fabrication. You wrote 20% when the real figure was 130%. Inventing numbers made you lowball your own work, because you weren't looking at the real ones.

---

## 8. Skills — what you can actually defend

**Strong, demonstrated, differentiating:** C. DPDK. VPP. Multi-core packet processing. NUMA-aware core pinning. Hash-based partitioning and lookup structures. Throughput benchmarking and saturation analysis. GDB. Linux systems programming. Kernel-bypass networking. Hardware offload constraints (NIC rule capacity).

**Real but ordinary:** Git. Shell. Code review. Basic C debugging.

**Legacy, four years stale — keep only if a JD asks:** React, Redux, Django, DRF, JavaScript, Python.

**Claimed with no evidence — cut:** Docker, CI/CD, SDN, DBMS, MySQL, REST API, Next.js, Node, Firebase, Tailwind, Bootstrap, Material UI, "Distributed Systems", "DSA", "OS".

**Learned, never applied — do not list as skills:** Machine learning (Andrew Ng / DeepLearning.AI course), LangChain, local model inference, RAG, LLD design patterns and SOLID/DRY/KISS/YAGNI, HLD basics.

**Notable absence for your target:** Valgrind, AddressSanitizer, `perf`, cache-miss profiling. You found an off-by-one memory error by stepping through GDB; a sanitizer would have caught it in one run. At Nvidia, Qualcomm, Arista or a trading firm these tools are assumed. This is a fast, high-return gap to close.

---

## 9. Confirmed gaps

State these accurately to yourself. They define the work ahead.

1. **No design ownership.** Every technical item is L2 or L3. In three years you have not owned a design end to end. This is the central SDE-II gap and no rewrite closes it.
2. **No cross-team communication.** Lab team, rollout team and other UPF teams all route through your lead. You have never explained or defended your work to anyone outside a three-person team.
3. **No live-site debugging.** You have never diagnosed a failure in a deployed system directly, only contributed instrumentation used by others.
4. **No self-directed output.** Three years of courses, videos and pattern lists with **zero artifacts.** Nothing built, shipped, published or public.
5. **Stale public presence.** GitHub shows two repos: a beginner tutorial follow-along and a 2023 college project.
6. **No mentoring, onboarding, interviewing, or design-doc authorship.**
7. **Narrow domain exposure.** No services, APIs, databases, cloud, or distributed systems experience.
8. **Everything assigned.** One self-initiated change in three years — the rule-factory refactor.

---

## 10. What to build next

Capacity: ~8 hours/day outside work. Timeline: wants to move as soon as possible.

**The honest read:** your resume is not your binding constraint — your evidence is. A truthful rewrite will be cleaner and better positioned, and it will still describe an engineer who has implemented other people's designs for three years. That surfaces in the loop. So: **rewrite the resume and start applying now**, but expect the first attempts to be calibration, and build in parallel.

**Direction.** You want to "rebuild" as a backend developer. Don't rebuild — **compound.** You have a scarce specialisation: you tune packet pipelines against a 100 GbE line rate and can read a VPP vector rate. Most backend candidates cannot. The winning story is not "I left systems for backend," it is "I do backend with systems-level performance depth" — which is exactly what Nvidia, Arista, Rubrik, Zscaler, Qualcomm and the Mumbai/Bengaluru trading firms hire for, and what distinguishes you inside Google and Amazon too. **Drop the ML/LangChain/RAG track.** It adds a fourth identity to a resume that couldn't decide between three, and you'd enter that market with no artifacts against people who have them.

**Priorities, in order:**

1. **Remove the fabricated metrics from your resume and LinkedIn this week.** Before anything else.
2. **Build one substantial thing you design yourself,** in your own lane. Something like a high-throughput C/C++ network service where you make and document every decision: threading model, partition key, data structures, memory strategy — then benchmark it properly with the methodology you already know, and write up the results. One deep project beats five shallow ones. The purpose is to generate L1 evidence, not to pad the projects section.
3. **Close the tooling gap.** Valgrind, ASan, `perf`, cache profiling. Fast, cheap, immediately usable at work.
4. **Convert LLD reading into artifacts.** Design something, write the doc, get it critiqued. Pattern recall scores nothing; design decisions under constraints score everything.
5. **Manufacture scope at Jio while you're still there.** Ask your lead for a piece of design rather than a spec. Volunteer for the lab-team interface so you have cross-team contact. Ask to be in the loop on a live-site issue. Six months of this changes what you can honestly claim — and it's free.
6. **Get your GitHub to reflect a working systems engineer.** Delete the tutorial repo.

**One practical caution:** 8 hours a day on top of a full-time job is not sustainable for the months this needs. Three to four focused hours daily, held for six months, will produce far more than three intense weeks followed by burnout.

---

## 11. Open items to verify

- [ ] Exact promotion date (HR portal or appraisal letter)
- [ ] Whether per-core throughput holds with all workers running concurrently, or degrades under NUMA/memory-bandwidth contention
- [ ] Whether a realistic deployment uses all 4 NUMA nodes — needed before claiming a system-level pps or Gbps figure
- [ ] Confirm the 16.6 Mpps / ~101 Gbps derivation against your own test results
- [ ] Number of distinct leaks the instrumentation surfaced
- [ ] Whether concurrent session/flow counts in production differ from the 260K × 24 test profile
- [ ] What is disclosable about the operator and deployment scale, and what is not
