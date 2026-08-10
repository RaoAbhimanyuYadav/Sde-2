# JD Gap Analysis — SDE-II Backend

Abhimanyu Yadav · 1 August 2026
Evidence source: `career-evidence-bank.md`. Nothing here is claimed that wasn't confirmed in the evidence interview.

**JD used.** Part A is the text you pasted — Amazon's standard SDE-II basic qualifications. Part B is a composite of requirements that appear in most SDE-II backend postings at top India product companies (Amazon, Google, Microsoft, Rubrik, Zscaler, Arista) but were absent from the four lines you gave me. Part B rows are marked **[composite]** and are not from a specific employer.

**Note on requirement 3.** The pasted JD compresses seven distinct competencies into one bullet. Scoring it as a single row would hide that you range from partial to zero across them, so it's decomposed.

---

## Part A — Requirements from the pasted JD

| # | Job requirement | Evidence from your background | Strength | Resume section | Recommended improvement |
|---|---|---|---|---|---|
| A1 | 2+ years non-internship professional software development experience | Jio Platforms, June 2023 – present = **3 yrs 2 mos** full-time. Shiryam (Jun–Sep 2022) is an internship and doesn't count toward this. | **Strong** | Experience header | Nothing to fix. Make dates unambiguous and stop labelling the Shiryam internship "Software Engineer" — misrepresenting an internship as full-time undermines a bar you already clear comfortably. |
| A2 | Experience programming with at least one software programming language | **C**, in production, for 3+ years, in a carrier-grade dataplane with DPDK and VPP. Depth is genuine: memory layout, pointer arithmetic, hash structures, multi-core concurrency. | **Strong** | Summary + Skills + Experience | Lead with **C**, not "C/C++". Your professional work is C; your only C++ artifact is a beginner tutorial. Claiming C++ parity invites a C++-specific interview you aren't ready for. |
| A3a | Coding standards | Review your peer's code locally. Rewrote a rule-construction module because you found it unreadable. No evidence of linting, style guides, or static analysis. | **Partial** | Experience | State the refactor plainly as readability-motivated. Don't inflate to "established coding standards". |
| A3b | Software architectures | Implemented a real architectural change — flow-keyed → session-keyed partitioning, flat table → two-level session/flow index. Design was your lead's. | **Partial** | Experience | Use *implemented / restructured*. The JD says "knowledge of", which you have — but the verb must not claim design ownership. |
| A3c | Code reviews | You review one peer's code. Informal, local, no PR/tooling process confirmed. | **Partial** | Experience (one clause) | Worth one clause, not a bullet. If there's a formal review process at Jio, confirm it — you didn't mention one. |
| A3d | Source control management | Git listed on resume. **No evidence of branching strategy, PRs, or merge workflow.** You described your lead manually combining changes before handing to test — that is not a modern SCM workflow. | **Partial / unverified** | Skills only | **Verify before claiming.** If you genuinely use feature branches and PRs, say so. If integration really is manual, leave it off entirely rather than implying a process you don't run. |
| A3e | Continuous deployments | **None.** 3–4 month release cycle, manual handoff to a lab team, canary at 1–2 sites, separate team owns rollout. CI/CD is on your resume with zero supporting evidence. | **Missing** | Remove from Skills | Delete "CI/CD". The canary-and-rollback path is real and worth stating — but it is release discipline, not continuous deployment. Don't conflate them. |
| A3f | Testing | Simulated-traffic testing and throughput benchmarking to saturation (vectors/call = 256). **No unit tests, integration tests, or automated suites mentioned.** | **Partial** | Experience | Claim *performance validation and benchmarking*, which is strong and true. Do not claim test-driven development or automated testing. |
| A3g | Operational excellence | **Effectively none.** No on-call, no live-site debugging, no metrics/alarms/dashboards, no incident response, no runbooks. One adjacent thread: you built the logging layer of leak instrumentation that diagnosed a deployed failure. | **Missing** | Experience (observability angle only) | This is Amazon's core cultural requirement and your largest gap. The only honest claim is the observability tooling. See "buildable gaps" below — this is the fastest one to close from inside your current job. |
| A4 | Contributing to the architecture and design of new and current systems (architecture, design patterns, reliability, scaling) | **Architecture:** contributed as implementer to a session-keyed redesign. **Design patterns:** read extensively, never applied — you work in C, which isn't OO. **Reliability:** leak instrumentation eliminated a crash class; zero rollbacks in 3 years. **Scaling:** ~24× steering-rule reduction, 6.24M-flow lookup collapsed to 260K sessions × ~24 flows, throughput tuned until the 100 GbE NIC not the CPU was the bottleneck. | **Partial** | Summary + Experience | The JD says *contributing to*, not *owning* — which is more favourable than the evidence bank's L2 tag implies. You can honestly claim contribution. Split this: reliability and scaling are your strongest sub-claims; design patterns is a genuine zero and shouldn't be implied anywhere. |

---

## Part B — Composite SDE-II requirements

| # | Job requirement | Evidence from your background | Strength | Resume section | Recommended improvement |
|---|---|---|---|---|---|
| B1 | Bachelor's in CS or related field **[composite]** | B.Tech Electronics & Communication, NIT Hamirpur, 2019–2023, CGPA 8.74. | **Strong** | Education | ECE is accepted as "related" everywhere, and NIT carries brand weight. Compress to two lines and move below Experience. Use "NIT Hamirpur" — better recognised than the expanded name. |
| B2 | Data structures and algorithms **[composite]** | 500+ LeetCode problems, contests. Applied: hash-indexed two-level lookup, cardinality reduction from 6.24M to 260K search space. | **Partial** | Experience (applied) — not Achievements | The applied work is the real evidence and belongs in Experience. **Remove the LeetCode count from the resume** — it signals preparation, not capability, and at SDE-II it reads junior. Keep it as a fact you can mention if asked. |
| B3 | Distributed systems / large-scale distributed applications **[composite]** | **None.** Your work is multi-core single-node. Currently claimed as a LinkedIn top skill and in your summary. | **Missing** | Remove everywhere | Delete from LinkedIn top skills and summary. This is the single most exposable claim you have — it collapses in the first five minutes of any screen. |
| B4 | Backend services, APIs, microservices **[composite]** | Only the Django/DRF timetable generator, Oct 2022 – Feb 2023, college-era, stack you no longer use. | **Missing** | — | Do not claim. This is the largest genuine gap between you and a generalist backend SDE-II role, and it's the main thing a self-directed project should address. |
| B5 | Databases — SQL or NoSQL **[composite]** | MySQL and DBMS listed on resume with no supporting evidence. College project used Django's ORM. | **Missing** | Remove from Skills | Delete "DBMS", "MySQL". "DBMS" as a skill is a coursework label and reads as a fresher tell. |
| B6 | Cloud platforms — AWS / GCP / Azure **[composite]** | **None.** | **Missing** | — | Don't claim. Note that on-prem carrier infrastructure experience is a legitimate answer to "why no cloud", but it is still a gap. |
| B7 | Containerisation and orchestration **[composite]** | Docker listed with no evidence. | **Missing** | Remove from Skills | Delete "Docker". |
| B8 | Production support, on-call, incident response **[composite]** | **None.** Confirmed: never debugged a live-site issue, never on-call. | **Missing** | — | See buildable gaps. |
| B9 | Debugging and troubleshooting complex issues **[composite]** | GDB, breakpoint stepping, print/log instrumentation. Found a silent packet-drop bug caused by a one-position memory offset error. Built logging for an OOM crash that surfaced only after **weeks of uptime** and **could not be reproduced locally**. | **Partial → Strong on the low-level axis** | Experience | This is better than you rate it. Lead the bullet with *"a failure that could not be reproduced locally"* — that framing is domain-neutral and lands with any backend interviewer. Note the tooling gap: no Valgrind, ASan or perf. |
| B10 | Cross-functional collaboration with stakeholders **[composite]** | **None.** Lab team, rollout team and other UPF teams all route through your lead. | **Missing** | — | Do not manufacture this. It is also a behavioural-round liability — see concerns. |
| B11 | Mentoring or guiding junior engineers **[composite]** | **None.** | **Missing** | — | Standard SDE-II expectation. Nothing to claim today. |
| B12 | End-to-end ownership and delivery **[composite]** | You own implementation → benchmarking → validation → lab handoff → canary → live sites, on a 3–4 month cycle. **Zero rollbacks in 3 years.** Scope is assigned by your lead. | **Partial** | Experience | The zero-rollback record is real, verifiable and currently absent from your resume. Add it. Frame the delivery chain honestly — you own execution, not scoping. |
| B13 | Performance optimisation and scalability **[composite]** | ~520K packets/sec/core; 4 NUMA nodes × 9 cores with 6–8 workers each; NUMA-local core pinning; you choose worker count and core→task assignment; benchmarked via VPP vector rate to vectors/call = 256; tuned until the 100 GbE NIC, not the CPU, was the ceiling; ~24× steering-rule reduction enabling NIC hardware offload. | **Strong** | Summary + Experience | **This is your differentiator and it should open the resume.** Most SDE-II candidates cannot profile, cannot explain a saturation methodology, and have never hit a hardware line-rate ceiling. Attribute the team's 2.3× throughput gain correctly — cache/prefetch/struct-alignment work was your lead's. |
| B14 | Design documentation and written communication **[composite]** | **None.** No design docs authored. You present results verbally to your lead. | **Missing** | — | Amazon in particular is a writing culture. A written design doc for a self-directed project would close this cheaply. |
| B15 | Object-oriented design / LLD **[composite]** | Read SOLID, DRY, KISS, YAGNI and the GoF patterns. **Never applied any of it** — your production language is C. | **Missing** | — | Do not list design patterns as a skill. Amazon runs an explicit OOD round at SDE-II; pattern recall scores nothing there. This is a real interview blocker, not just a resume gap. |
| B16 | Agile / structured SDLC **[composite]** | Defined release pipeline: local test → simulated traffic → lab validation → 1–2 site canary → rollback path → separate rollout team. Tasks assigned by lead. | **Partial** | Experience | Real process discipline, worth one clause. Don't call it Agile unless Jio actually runs sprints — you didn't mention any. |

---

## The five most important requirements

Ranked by what actually decides the outcome, not by JD order.

**1. Contributing to architecture and design (A4).** This is the explicit line separating SDE-I from SDE-II, and it's the one requirement the JD spells out in full. You are **partial**: a genuine contribution to a real architectural change, but as implementer. Favourable detail — the JD says *contributing to*, which you can honestly claim. Unfavourable detail — the interview will probe for design decisions, and yours belong to your lead.

**2. Operational excellence (A3g).** At Amazon this is not a checkbox; it's Ownership and Dive Deep expressed as engineering practice, and it appears in the behavioural rounds regardless of the technical outcome. You are at **zero**: no on-call, no live-site debugging, no alarms or dashboards. Your largest single gap against this specific employer, and the cheapest to start closing from inside your current job.

**3. Professional SWE practices — SCM, code review, testing, CD (A3c–A3f).** Collectively **partial to missing**. A 3–4 month manual release cycle with lead-performed integration is a long way from what an Amazon interviewer assumes as baseline. Expect direct questions about how code gets from your machine to production, and prepare an honest answer that emphasises the canary and rollback discipline rather than pretending to CI/CD.

**4. Programming language depth (A2).** **Strong**, and it's your clearest pass. Three years of production C in a system where mistakes cost real traffic. Protect it by dropping the C++ claim — an interviewer who probes C++ specifics will find a tutorial project, and that contaminates the credibility of the C claim standing next to it.

**5. Reliability and scaling (part of A4).** **Partial, and your best route into A4.** You have a crash class eliminated, zero rollbacks, a 24× structural reduction, and line-rate saturation. These are the sub-claims to lead with, because they're true, measurable, and translate out of telecom without difficulty.

---

## Strongest reasons to shortlist you

1. **Clears the experience gate cleanly.** 3 years 2 months full-time, no ambiguity.
2. **Production C in a system where failure is expensive.** Carrier dataplane code reaching live sites in a national mobile network. Most SDE-II applicants have never shipped into an environment with that blast radius.
3. **Performance depth that is genuinely scarce.** You reason about NUMA locality, core affinity, cache behaviour and line-rate ceilings as routine work. The large majority of backend SDE-II candidates cannot profile a system or explain why it's slow.
4. **You can explain your measurement methodology.** VPP vector rate, vectors/call saturating at 256, driving offered load until you hit it. Asked "how did you know it got faster," the median candidate says "we benchmarked it." That gap is a real differentiator.
5. **A concrete architectural contribution with a structural result.** Re-keying the partition from flow to session eliminated cross-core locking, collapsed the lookup space by an order of magnitude, and reduced steering rules ~24× — which brought them inside NIC hardware capacity and moved classification out of the software path entirely.
6. **A reliability outcome with a clean before/after.** Weeks-to-OOM crash class, root-caused to timer-expiry paths not releasing memory, no recurrence since.
7. **Zero rollbacks in three years.** Everything you've shipped passed lab validation and canary into a live network. Verifiable and currently absent from your resume.
8. **Credible screening profile.** NIT Hamirpur, CGPA 8.74, 500+ LeetCode — likely to clear the DS&A rounds that eliminate most applicants.

---

## Biggest concerns a recruiter or hiring manager will have

1. **Three years without owning a design.** Every technical item is implement-from-spec. The JD asks specifically about contributing to architecture and design, and a competent interviewer will find the boundary within two follow-up questions.
2. **Nothing that resembles the actual job.** No services, APIs, databases, cloud, or distributed systems. For a generalist backend role this is the substance of the work, and you have none of it.
3. **No operational ownership.** Never on-call, never debugged a live system. At Amazon this is disqualifying-adjacent at SDE-II.
4. **No cross-team evidence, which breaks the behavioural rounds.** Amazon's loop demands stories about disagreement, influencing without authority, earning trust, and dealing with ambiguity. Everything you've done was assigned by one person and communicated to one person. **You currently have no material for at least four Leadership Principles**, and this will fail you faster than any technical gap.
5. **Domain lock-in.** "5G UPF" reads as telecom to a generalist reviewer, and telecom-to-product-company transitions carry a presumption of narrowness. The work transfers; the vocabulary doesn't, and the resume currently does nothing to translate it.
6. **Fabricated metrics still live.** The 50% CPU and 20% throughput figures remain on your resume and public LinkedIn, alongside a bullet describing your lead's work as yours. If these survive to an interview, nothing else in this document matters.
7. **No applied OO design.** Amazon runs an explicit LLD/OOD round at SDE-II. You've read the patterns and never used them, and you work in a non-OO language.
8. **Title confusion.** "Manager, Software Design and Development" will be misread as people management, then found not to be.
9. **Four competing identities.** Dataplane engineer, full-stack web developer, ML/LangChain learner, GATE candidate. A recruiter spends six seconds and needs one.
10. **A release cadence that will read as slow.** 3–4 months per cycle, manual integration. Expect scepticism about velocity from a company that deploys continuously.

---

## Keywords you genuinely qualify to use

Every term below traces to confirmed evidence.

**Core, fully supported:** C · DPDK · VPP · Linux systems programming · kernel-bypass networking · packet processing · multi-core concurrency · multi-threaded systems · NUMA-aware core pinning · CPU core affinity · performance optimisation · throughput optimisation · benchmarking · saturation testing · low-latency systems · hash-based partitioning · partition key design · data structure design · cardinality reduction · lookup optimisation · memory management · memory-leak detection · observability instrumentation · GDB · low-level debugging · race conditions · shared-state contention · lock elimination · hardware offload · NIC steering · production systems · carrier-grade systems · code review · Git · canary deployment · rollback · release validation

**Usable with care:** *scalability* — true in the narrow sense of session and flow cardinality and per-core throughput; do not let it imply horizontal or distributed scaling. *Architecture* — only as "contributed to" or "implemented". *Reliability* — supported by the crash-class elimination and the zero-rollback record. *Systems design* — only about the redesign you implemented, never as a general competency.

**Do not use:** distributed systems · microservices · REST APIs · cloud / AWS / GCP / Azure · Docker · Kubernetes · CI/CD · continuous deployment · MySQL · DBMS · NoSQL · design patterns · SOLID · object-oriented design · scalable architectures · SDN · machine learning · LangChain · RAG · full-stack · React / Node / Next.js / Django / Firebase / Tailwind / Bootstrap / Material UI · "C/C++" as a paired claim · on-call · production incident response · mentoring · stakeholder management

---

## Experience to remove or shorten

**Remove entirely**

- The fabricated 50% CPU and 20% throughput metrics — resume *and* LinkedIn, before anything else.
- The bullet claiming memory management, cache-aware optimisation, prefetching and streamlined code paths. That is your lead's work.
- The C++ / Raylib game project. Axe Game, Dapper Dasher and Classy Clash are the three projects from a well-known beginner course; any C++ engineer recognises them instantly.
- "Distributed Systems" from your LinkedIn top skills and summary.
- The full-stack skills block: React, Next, Django, Redux, Node, Material UI, Bootstrap, Tailwind, Firebase.
- Unevidenced skills: Docker, CI/CD, SDN, DBMS, MySQL, REST API.
- "DSA" and "OS" as listed skills — coursework labels.
- GATE qualification and score. Signals PSU/M.Tech intent, irrelevant here.
- The 500+ LeetCode line. Keep the fact for conversation; it doesn't belong on an SDE-II resume.
- Photo, full home address with PIN code, and the auto-generated `\today` footer.

**Shorten**

- **Shiryam** → one line at most: internship, dates corrected to 14 Jun – 14 Sep 2022, company name corrected to "Technologies", title corrected to intern. The PPO offer is the only detail with signal. Cutting it entirely is also defensible.
- **Timetable generator** → one line, or cut. Its only remaining value is showing you've built something end-to-end; it's four years stale and in a stack you've abandoned.
- **Education** → two lines. Degree, NIT Hamirpur, dates, CGPA. Move below Experience.
- **Jio bullets** → from six to four, with the two session-partitioning bullets merged into one and rewritten with honest verbs.

**Add (currently missing, fully supported)**

- A positioning summary. `summary.tex` is entirely commented out.
- System scale: per-core throughput, core and NUMA topology, session and flow counts, the 100 GbE ceiling.
- Team size — two engineers owning dataplane optimisation for a national carrier's UPF.
- Zero rollbacks across three years of shipped changes.
- Title progression from Graduate Engineer Trainee, shown as one line without the word "Manager" standing alone.

---

## Buildable gaps — closeable before you apply

Distinguished from permanent gaps because each is genuinely achievable, and none requires claiming anything untrue today.

| Gap | How to close it | Time |
|---|---|---|
| A3g Operational excellence | Ask your lead to be included on a live-site issue. Ask the lab team for failure logs and analyse them. Any of this creates a real story. | Weeks, free, inside your current job |
| A3d/A3f SCM and testing | Confirm what Jio actually runs. If integration is manual, write unit tests for your own module and use proper branching on your side project. | Weeks |
| B4 Backend services | One self-designed service you build end to end — every decision yours, benchmarked with the methodology you already know, written up. | 2–3 months |
| B14 Design documentation | Write the design doc for that project before you write the code. Closes a real gap and improves the project. | Days |
| B15 OOD / LLD | Design and build something object-oriented so patterns become applied rather than read. Required for the Amazon OOD round regardless. | 4–6 weeks |
| B9 tooling | Learn Valgrind, AddressSanitizer and `perf`. Immediately usable at work, and expected in any serious C role. | 1–2 weeks |
| Concern 4 — behavioural material | Deliberately create cross-team contact now, so you have Leadership Principle stories in three months rather than none. | Ongoing |

**Sequencing.** Fix the fabricated metrics this week. Rewrite the resume next. Apply to non-priority companies immediately to calibrate. Hold your highest-preference applications until the self-directed project exists — on current evidence, applying to Amazon SDE-II today most likely produces a rejection that locks you out for 6–12 months, which is a high price for a application you could make far stronger in a quarter.
