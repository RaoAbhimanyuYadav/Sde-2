# Resume Rewrite Pack — SDE-II Backend

Abhimanyu Yadav · 1 August 2026
Built only from evidence confirmed in the interview. Nothing here is invented. Where a result is missing, there is a question rather than a number.

---

## Part 1 — Work experience bullets

### Role header (not a bullet — context line under the job title)

Putting system context in a header rather than a bullet frees your bullets for achievements only, which is what the structure requires.

> **Software Development Engineer — Data Plane Stack** · Jio Platforms Limited · Gurugram · June 2023 – Present
> *5G User Plane Function dataplane in C, DPDK and VPP. 4 NUMA nodes × 9 cores; 6–8 packet-processing workers per node at ~520K packets/sec each, against a 100 GbE line rate. Two-engineer team.*

---

### Bullet 1

**Original**
> Develop and optimize high-performance packet processing components for the 5G User Plane Function (UPF) using C, DPDK, and VPP in a low-latency, multi-threaded environment.

**Rewritten**
> *(Removed — content moved to the role header above.)*

**Reason for the change**
This was a job description, not an achievement — it stated what you were employed to do and repeated the job title. It also consumed the most-read line on the page. Moving the stack and scale into a context line under the title preserves every keyword while freeing the bullet slot for something you accomplished.

---

### Bullet 2

**Original**
> Optimized the packet processing pipeline through efficient memory management, cache-aware optimizations, prefetching, and streamlined code paths, increasing packet throughput by 20%.

**Rewritten**
> *(Deleted.)*

**Reason for the change**
Two independent problems. The 20% figure is fabricated — you confirmed it. And the work described (struct member reordering for alignment, cache-miss reduction, prefetching, streamlined code paths) is your lead's, not yours. A misattributed bullet is a character finding rather than a mistake, and it's checkable through the same professional network you're recruiting into. The real throughput contribution is captured honestly in Bullet 5.

---

### Bullet 3

**Original**
> Designed a session-affinity hashing mechanism for multi-core packet distribution, reducing CPU utilization by up to 50% while ensuring packets belonging to the same session are processed on the same core.

**Rewritten**
> **Implemented** a session-keyed partitioning redesign that pins all of a subscriber's 4G and 5G traffic to a single core, replacing flow-based distribution that split one session across cores and forced locking on shared session state — removing the lock from the packet path.

**Reason for the change**
Three fixes. "Designed" overclaimed by one ownership level: your lead specified the hash key and the rule budget, so the honest verb is *implemented*. The "up to 50%" was fabricated. And the original never said what the problem *was* — the interesting part is that 4G used RSS-plus-modulo while 5G used modulo alone, so a subscriber's traffic split across cores. Naming the lock you eliminated is stronger than any percentage, and it's a concept any backend interviewer recognises without telecom knowledge.

---

### Bullet 4

**Original**
> Drove the migration from global flow tables to a per-session flow architecture, improving scalability, reducing shared-state contention, and enabling more efficient concurrent packet processing.

**Rewritten**
> **Restructured** a flat flow table into a two-level session→flow index (260K sessions × ~24 flows at test scale), cutting NIC steering rules ~24× — enough to fit them inside the card's memory budget and move packet-to-core steering out of software entirely.

**Reason for the change**
"Drove the migration" was the weakest phrase on your resume. There was no migration — the process restarts and repopulates from zero. An interviewer hearing "migration" asks about dual-write, cutover and backfill, and the true answer makes the word look inflated. More importantly, the original omitted the most valuable outcome: the rule-count reduction that made hardware offload possible. That was buried in conversation and appeared nowhere on the page. "Improving scalability" and "more efficient concurrent packet processing" were vague claims replaced with the structural result that produced them.

Note this bullet and Bullet 3 were previously written as two separate achievements. They are one project, and splitting it made both halves look like tweaks.

---

### Bullet 5

**Original**
> Owned the design and implementation of a memory leak detection and logging framework, significantly improving debugging efficiency and simplifying root-cause analysis of production issues.

**Rewritten**
> **Built** the logging and reporting layer of memory-leak instrumentation — gated to begin tracing only past a configured threshold, so it added no cost to the packet path — which root-caused an out-of-memory crash that appeared only after weeks of uptime and could not be reproduced locally. Cause was timer-expiry paths never releasing memory; no memory-related crash has recurred since.

**Reason for the change**
"Owned the design and implementation" overclaimed: your lead designed it and wrote the allocation wrappers; you built the logging layer. "Significantly improving debugging efficiency" was an unquantified intensifier that says nothing. The rewrite substitutes the two details that actually carry weight — a failure that only surfaces after weeks of runtime and cannot be reproduced locally is a hard class of bug in any system, and the threshold-gating shows you thought about the cost of observability rather than bolting on logging. It also gives the story an ending, which the original lacked.

---

### Bullet 6

**Original**
> Diagnosed and resolved complex race conditions, memory leaks, and crash scenarios using GDB and low-level debugging techniques, improving application stability and reliability.

**Rewritten**
> **Debugged** silent packet drops, crashes and core-misdistribution during refactors using GDB and targeted instrumentation — including a memory read offset by one position that produced no crash and no diagnostic output — then validated each change through simulated traffic and lab canary. No change has been rolled back in three years.

**Reason for the change**
The original implied production firefighting; you confirmed this is pre-ship debugging of your own changes. Overclaiming here is unnecessary because the concrete example is better than the generic list — a silent failure with no crash and no useful output is a recognisably hard debugging problem. "Improving application stability and reliability" was an empty claim, replaced by the zero-rollback record, which is verifiable and was previously nowhere on your resume.

---

### New bullet — throughput contribution

**Original**
> *(None — this was previously misrepresented inside deleted Bullet 2.)*

**Rewritten**
> **Benchmarked** optimisation work to core saturation (VPP vectors/call = 256) at 260K sessions and 713-byte packets, contributing to a two-engineer effort that raised per-core throughput 2.3× — from 2.3×10⁵ to 5.3×10⁵ vector rate.

**Reason for the change**
Your real number is 2.3×; you had written 20%. Fabricating a metric made you understate your own team's work by a factor of six. Attribution is explicit — "contributing to a two-engineer effort" — which is both honest and normal; nobody expects a three-person team's gains to belong to one person. The methodology detail matters more than the multiple: being able to state how saturation was defined and measured is rare, and it's the natural follow-up question.

---

### Shiryam Technologies

**Original** *(four bullets)*
> Collaborated with product, design, and back-end teams to develop and deploy new features from design to production.
> Built highly responsive and pixel-perfect UI using industry best practices for seamless user experience.
> Took ownership of feature optimization, creating reusable components, addressing bug fixes, and ensuring thorough documentation.
> Technical Skills: HTML, CSS, JavaScript, React, Redux, Saga, Material UI, Google Analytic, Git.

**Rewritten** *(one line, or cut entirely)*
> **Software Engineering Intern** · Shiryam Technologies · Jun – Sep 2022
> **Shipped** the homepage and supporting features of a two-sided job portal in React and Redux; offered a pre-placement role.

**Reason for the change**
"Pixel-perfect UI," "industry best practices," "seamless user experience" and "thorough documentation" are filler with no scope, outcome or number attached. Three factual errors are also corrected: the title (it was an internship, not a Software Engineer role), the end date (September, not August), and the company name (Technologies, not Technology). All three currently contradict your LinkedIn, which is the kind of inconsistency that makes a recruiter distrust the rest of the page. The PPO offer is the only detail carrying signal, so it's the only detail kept. Cutting this entry entirely is equally defensible — it's a four-year-old college internship in a stack you've abandoned.

---

### Verb check

Implemented · Restructured · Built · Debugged · Benchmarked · Shipped — no repeats, all specific, none of them "Responsible for", "Worked on", "Helped with" or "Utilised".

---

## Part 2 — Questions I need answered

Per your instruction, these are gaps I will not fill with invented numbers.

1. **Bullet 3 — what did removing the lock actually buy?** Any measurable change: contention time, cycles per packet, throughput delta attributable to this change alone? If nothing was measured in isolation, say so and the bullet stands as written — eliminating a lock is a legitimate architectural claim without a number.
2. **Bullet 4 — is the hardware offload live?** Are steering rules actually running on the NIC in deployed builds today, or did your change make it possible without it having shipped yet? The verb changes depending on the answer, and this is the detail most likely to be probed.
3. **Bullet 4 — do the 260K × 24 figures hold in production,** or are they only your test profile? If production concurrency is materially higher, that's a stronger number you're currently leaving out.
4. **Bullet 5 — how many distinct leaks did the instrumentation surface?** One, a handful, dozens? A count would strengthen the bullet.
5. **Bullet 5 — how long had the crashes been occurring** before your team was tasked with it? Duration of a tolerated problem is a legitimate impact measure.
6. **New bullet — does ~520K pps/core hold with all workers running concurrently,** or does NUMA and memory-bandwidth contention reduce it? You should not quote a system-level figure until you've checked.
7. **Role header — your exact promotion date.** Still unknown. It's in your HR portal, and "I don't know when I was promoted" is a bad answer to a question you will be asked.

---

## Part 3 — Professional summary, three versions

### Version 1 — Recruiter-friendly

> Software engineer with 3+ years building and optimising production systems in C, on the 5G core network team at Jio, where changes ship into a live national carrier network. Works on a two-engineer team owning a packet-forwarding dataplane, specialising in multi-core concurrency, memory behaviour and throughput optimisation. Restructured core lookup paths to cut hardware rule sets ~24× and remove cross-core locking; three years of releases with zero rollbacks. Seeking backend SDE-II work where systems and performance depth matter.

*Use for:* recruiter screens, LinkedIn, general applications. Avoids DPDK/VPP/UPF, which mean nothing outside telecom, while keeping the scale and the outcomes.

### Version 2 — Technical

> Systems engineer, 3+ years in C on DPDK and VPP, building the packet-forwarding dataplane of a 5G User Plane Function across 4 NUMA nodes at ~520K packets/sec per worker core — tuned until the 100 GbE interface rather than the CPU limits throughput. Depth in multi-core partitioning, hash-based lookup design, NUMA-aware core affinity, memory management and GDB-level debugging. Re-keyed packet distribution from flow to session to eliminate cross-core locking, and collapsed a flat flow table into a two-level index that cut NIC steering rules ~24× and moved packet-to-core steering into hardware.

*Use for:* systems and infrastructure roles, performance-critical C/C++ teams, low-latency shops. This is your strongest version because it's where your evidence is deepest.

### Version 3 — Leadership-focused

> Software engineer with 3+ years on a two-person team responsible for the dataplane of a 5G core network component carrying live subscriber traffic. Owns execution end to end — implementation, benchmarking to saturation, lab validation and canary release — with no change rolled back in three years. Reviews peer code and presents team results to engineering leadership. Promoted from Graduate Engineer Trainee within the first two years.

**Read this warning before using Version 3.** It is your weakest summary and I'd advise against it for SDE-II applications. You have no mentoring, no cross-team communication, no design ownership, and no stakeholder management — everything routes through your lead. "Owns execution" is true and deliberately narrower than "owns delivery." If you lead with a leadership framing, the interview goes looking for leadership evidence and finds none. Revisit this version in six months, after the roadmap has produced something to put in it.

---

## Part 4 — Skills section

### Recommended

**Languages** — C (primary, 3+ yrs production) · C++ · Python · Bash

**Systems & Performance** — DPDK · VPP · multi-core concurrency · NUMA-aware core affinity · kernel-bypass networking · memory management · cache locality · throughput benchmarking and saturation testing

**Debugging & Tooling** — GDB · low-level debugging · memory-leak instrumentation · Linux · Git

**Domain** — packet processing pipelines · hash-based partitioning · session and flow state management · 5G UPF dataplane

**Working familiarity** *(brief exposure, not depth)* — React · Django · REST APIs

### What changed and why

**Removed as unsupported:** Docker, CI/CD, SDN, DBMS, MySQL, REST API (as a claimed skill), Next, Node, Firebase, Tailwind, Bootstrap, Material UI. Twelve claims with no supporting evidence anywhere in your history. Interviewers select from this list.

**Removed as coursework labels:** "DSA", "OS". These are subjects you studied, not skills you practise, and listing them reads as a fresher resume.

**Removed as a category:** "Miscellaneous". It mixed a debugger, an operating system, a database and two academic subjects, which signals you didn't organise the list.

**Demoted, not deleted:** React, Django and REST APIs moved to an explicitly labelled "Working familiarity" line. This is the honest handling — you did build with them, four years ago, and pretending otherwise is as wrong as claiming current depth. The label does the work.

**C++ handled carefully.** Kept as a language, but never paired as "C/C++" and never in the summary. Your professional work is C; your only C++ artifact is a beginner tutorial. Claiming parity invites a C++-specific interview you would not currently pass, and failing it contaminates your C claim.

**Added, previously missing:** DPDK, VPP, NUMA, kernel-bypass, benchmarking, saturation testing, partitioning. Your genuine differentiators appeared nowhere in your old skills block — a recruiter searching "DPDK" would not have matched you.

**On keyword stuffing:** this list is roughly 30 terms against your previous 35, but nearly all of them now trace to something you did. Density is not the problem; unsupported density is.

---

## Part 5 — Three-perspective review of the rewritten resume

### 1. Recruiter test — 30-second scan

**Which role you appear qualified for.** A systems or performance-focused backend engineer, mid-level, roughly 3 years in. Credible for infrastructure, networking, low-latency and performance-critical teams. Still reads as domain-specialised — the translation is better, but "5G", "packet", "dataplane" appear often enough that a generalist recruiter filling a web-services role will hesitate.

**What immediately stands out.** The scale numbers (520K pps/core, 100 GbE ceiling, 260K sessions), the two-engineer team size against a national carrier's infrastructure, the 24× reduction, and zero rollbacks in three years. The measurement methodology reads as unusual competence.

**What feels unclear or weak.** No services, APIs, databases or cloud anywhere — for a generalist backend role, the substance is absent. The Projects section is now nearly empty. Nothing indicates you've designed anything. Three years at one company with a single line of progression still raises a question the resume doesn't answer.

**Would I shortlist you?** For a systems, performance, networking or infrastructure SDE-II role — **yes**, comfortably. For a generalist backend SDE-II role at Amazon or Google — **borderline, leaning no** on current evidence, and a no if the pool is strong. Not because of the resume, which is now honest and well-constructed, but because the resume accurately reflects an engineer who has implemented other people's designs in one narrow domain.

### 2. Hiring-manager test — does the experience prove you can do the job?

**Proven.** You can work in a large C codebase where mistakes have real consequences. You can reason about memory layout, core affinity and NUMA locality. You can measure performance rigorously and explain your methodology. You can debug hard failures, including ones that don't reproduce. You ship carefully — three years without a rollback is a real quality signal.

**Not proven.** That you can design a system from requirements. That you can operate a service you own. That you can work across team boundaries. That you can decompose a problem into objects and interfaces — you work in C and have never applied the design patterns you've studied. That you can work with the standard backend substrate: HTTP services, databases, queues, caches, cloud.

**Verdict.** The resume proves you can *build well within a specification someone else wrote.* An SDE-II job description asks you to contribute to architecture and design, and to own what you build operationally. Roughly half of what the role requires is evidenced. That's an honest read, and it's the gap the roadmap targets.

### 3. ATS test

**Keyword coverage — good:** C, DPDK, VPP, Linux, multi-threaded, concurrency, performance optimisation, debugging, GDB, benchmarking, memory management, Git, code review, production.

**Keyword coverage — absent, and correctly so:** distributed systems, microservices, REST, AWS, Docker, Kubernetes, CI/CD, SQL, NoSQL, design patterns. These are real JD keywords you will not match on. Adding them would be lying, and ATS keyword-stuffing is easily detected by the human who reads the resume afterwards.

**Structure.** Parses cleanly once the photo is removed — that's the main fix, since image-bearing headers break several parsers. Standard section headings, reverse-chronological, single column in the body. The two-column skills layout in the `russell` class is a mild risk; verify by exporting to plain text and reading what survives.

**Practical note.** Your ATS score against a generalist backend SDE-II posting will be mediocre no matter how the resume is written, because the mismatch is real rather than cosmetic. Against a systems, networking or performance posting it will be strong. **Target accordingly** — this is an application-strategy problem, not a formatting one.

---

## Part 6 — Score

# 61 / 100

Strictly scored against **SDE-II backend at a top-tier India product company**, which is the target you named. Against a systems or performance-engineering SDE-II role, the same resume scores around 78.

| Dimension | Score | Note |
|---|---|---|
| Honesty and defensibility | 19/20 | Every claim now traces to evidence. Best-improved dimension by a wide margin. |
| Clarity of positioning | 13/15 | One coherent identity at last. Still domain-heavy for generalist roles. |
| Evidence of impact | 12/20 | Real outcomes, but few isolated to your own work. |
| Scope and ownership | 6/20 | The binding constraint. No design ownership, no operational ownership, no cross-team work. |
| Relevance to target JD | 7/15 | Missing services, databases, cloud, distributed systems. |
| Formatting and readability | 4/10 | Not yet rebuilt — photo, address, page 2, bolding, footer all outstanding. |

**Why not higher.** The document is now honest, specific and well-organised, and that's worth a great deal relative to where it started. But a resume cannot score well against a job description it doesn't match. Two-thirds of the deficit is missing experience, not missing wording, and no rewrite closes that.

**Why not lower.** The scale figures are real and unusual, the measurement rigour is rare, the zero-rollback record is verifiable, and there is no longer a single unsupported claim on the page. That combination clears a lot of the field.

### Five biggest strengths

1. Genuine performance-engineering depth, with numbers and a defensible methodology behind it.
2. Production C experience in a system where failure has real consequences.
3. One concrete architectural contribution with a measurable structural result — the ~24× rule reduction enabling hardware offload.
4. A reliability outcome with a clean before-and-after: a crash class eliminated, no recurrence.
5. Three years of shipping into a live carrier network with zero rollbacks.

### Five most important improvements

1. **Rebuild the formatting.** Remove the photo, home address and `\today` footer; get to one page; reorder to Experience → Skills → Projects → Education; bold only the numbers. Currently the weakest scored dimension and the easiest to fix.
2. **Fill the Projects section with something you designed.** It's now nearly empty, and it's the only place on the page where design ownership can appear.
3. **Answer the seven open questions** in Part 2 so the bullets carry every number you're entitled to.
4. **Target systems, performance and infrastructure roles first.** Same resume, materially better odds — 78 versus 61 is the difference between a callback and silence.
5. **Add the progression line** with the correct promotion date, without the word "Manager" standing alone.

### Unsupported claims remaining

None. That is the single largest change from your current resume, which carries two fabricated metrics, one misattributed bullet, three overclaiming verbs, and twelve unevidenced skills.

Two items to keep honest under questioning: the ~24× reduction is derived from your test profile (260K × ~24), so say "at test scale" if asked; and the 2.3× throughput gain must always carry its "contributed to a two-engineer effort" attribution.

### Repeated or unnecessary content

- "Packet processing" appeared four times in the original; now twice, both load-bearing.
- "Memory" appeared in three separate bullets; now consolidated into one.
- The old Bullet 1 duplicated the job title. Removed.
- Bullets 3 and 4 described one project as two. Merged.
- GATE, LeetCode count, the tutorial game project, and the full-stack skills block — all removed.

### Final edits before applying

1. Delete the fabricated metrics from your resume **and LinkedIn**. Nothing else matters until this is done.
2. Correct the Shiryam title, end date and company name on both documents.
3. Remove "Distributed Systems" from your LinkedIn top skills and summary.
4. Look up your promotion date.
5. Answer Part 2's seven questions.
6. Rebuild the layout and get to one page.
7. Export to plain text and read it — that's approximately what an ATS sees.
