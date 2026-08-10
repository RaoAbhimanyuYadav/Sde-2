# LinkedIn Profile — Complete Rewrite

Abhimanyu Yadav · 4 August 2026 · every section, in the order LinkedIn presents them.

Everything below is **current-state and true today**. Nothing here needs the roadmap finished first. Section 20 lists what gets added at each checkpoint.

---

## Before you touch anything: turn off activity broadcasts

**Settings → Visibility → Share profile updates with your network → OFF.**

Do this first. You are about to make thirty edits, and by default LinkedIn broadcasts each one to your network — which includes your lead, your peer and everyone else at Jio. Thirty profile updates in one evening from an employed engineer reads as exactly what it is. Turn it back on later, selectively, when you have a project to announce.

**Do this second:** open your resume PDF beside the browser. Every fact below must match it exactly. A recruiter who cross-references the two documents and finds a discrepancy stops trusting both, and that is the specific failure this rewrite exists to prevent.

---

## 1. Name and pronouns

**First name:** Abhimanyu
**Last name:** Yadav

Your public URL is `linkedin.com/in/rao-abhimanyu-yadav` and your GitHub is `RaoAbhimanyuYadav`, so "Rao" appears in both handles but in neither document as a name. That is fine — leave the URL alone, because changing it breaks every link on your resume, in your email signature and in any application already submitted. Just be aware a recruiter may address you as Rao.

Pronouns: optional, no impact either way.

---

## 2. Profile photo and banner

**Photo.** Required — profiles with one get materially more recruiter attention, and its absence reads as an abandoned account. Plain background, head and shoulders, neutral expression, taken on a phone in daylight against a wall. It does not need to be professional photography and should not be a cropped group photo or a wedding picture.

Note the asymmetry with your resume, where the photo was removed because image-bearing headers break ATS parsers. LinkedIn has no such constraint. Different document, different rule.

**Banner.** Optional. The default blue is neutral and fine. If you want one, use something plain — do not use a stock photo of code on a dark screen.

---

## 3. Headline

**Limit: 220 characters.** This is the single highest-leverage field on the profile: it appears in every search result, every connection request and every recruiter list, and LinkedIn Recruiter weights it heavily in matching.

**Your current headline:**

> SDE @Jio | Backend Systems | C/C++ | Distributed Systems | Linux | Multithreading | Performance Optimization | Alumni @NIT Hamirpur

Four problems. "Distributed Systems" is unsupported and must go — you have no distributed systems experience until roadmap Phase 4. "C/C++" claims parity you do not have; your production work is C. "Backend Systems" is vague and, as written, slightly untrue. "Alumni @NIT Hamirpur" is a fresher signal — at three years, your college belongs in the Education section, not the headline.

**Recommended (148 characters):**

```
Software Development Engineer at Jio | Production C on a 5G packet dataplane — DPDK, VPP, multi-core performance | Systems engineering, NIT Hamirpur
```

**Alternative, more search-literal (120 characters):**

```
SDE at Jio · C · DPDK · VPP · Linux · Multi-core concurrency and performance optimisation on a 5G core network dataplane
```

Use the first if you care more about how a human reads it, the second if you care more about keyword matching. Both are defensible. Neither says "open to opportunities" — do not put that in your headline while employed at Jio; there is a dedicated setting for it (Section 19) that shows only to recruiters.

---

## 4. About

**Limit: 2,600 characters.** Only the first ~300 render before "…see more", so the first two lines have to earn the click.

Written in first person, which is correct for LinkedIn and wrong for a resume.

```
I write C for the packet-forwarding dataplane of a 5G core network at Jio — the component that classifies and forwards traffic for hundreds of thousands of concurrent subscriber sessions, on dedicated cores with a kernel-bypass stack, tuned until the network card rather than the CPU is the limiting factor.

Day to day that means multi-core partitioning, memory layout, lock contention, and measurement. Some specifics:

• ~520K packets/sec per worker core, across 4 NUMA nodes, against a 100 GbE line rate.

• Implemented a session-keyed partitioning redesign that pins all of a subscriber's 4G and 5G traffic to a single core, replacing flow-based distribution that split one session across cores and forced locking on shared session state — removing the lock from the packet path.

• Restructured a flat flow table into a two-level session→flow index (260K sessions × ~24 flows at test scale), which cut NIC steering rules ~24× and brought them inside the card's memory budget, moving packet-to-core steering out of software entirely.

• Built the logging and reporting layer of memory-leak instrumentation — dormant until a configured threshold, so it costs nothing on the packet path — used to root-cause an out-of-memory crash that only surfaced after weeks of uptime and could not be reproduced locally. Cause was timer-expiry paths never releasing memory. The crash class has not recurred.

• Three years of releases into a live carrier network with nothing rolled back.

I work on a two-engineer team, which means I benchmark, validate and canary my own changes rather than handing them off. I can tell you precisely how saturation was defined and measured on any number above — that part is the part I enjoy.

I'm currently broadening into the standard backend substrate alongside the systems work: HTTP services, PostgreSQL, caching, queues and cloud, plus profiling tooling I've never needed in a VPP environment.

Happy to talk to anyone working on systems, infrastructure, performance or backend engineering.

raoyadavabhi@gmail.com
```

**Two notes.**

The last line before your email is a mild availability signal. It is honest, it does not say you are job hunting, and it is the kind of thing employed engineers write. If you would rather have zero signal, delete that line — the profile works without it.

The paragraph beginning "I'm currently broadening" is true today (Phase 1 and 3 are underway) and it does useful work: it pre-empts the obvious objection that you have no backend substrate, by showing you know that and are addressing it. Delete it if you are not actually doing the work. It is not a placeholder.

---

## 5. Featured

Leave empty for now. It exists to pin links and it currently has nothing worth pinning — a beginner tutorial repository and a 2023 college project would make the section actively harmful.

This becomes one of your strongest sections at the month-4 checkpoint, when the key-value cache repository and its design document go here. See Section 20.

---

## 6. Experience — Jio, position 1

LinkedIn lets you list two positions under one company, which is how progression is displayed. Use it. This solves the grade-title problem cleanly: the progression is visible without the word "Manager" ever appearing.

| Field | Value |
|---|---|
| Title | `Graduate Engineer Trainee` |
| Employment type | Full-time |
| Company | Jio Platforms Limited |
| Start | June 2023 |
| End | **‹Month Year›** — look this up in your HR portal |
| Location | Gurugram, Haryana, India · On-site |
| Description | *leave blank* |

Leave the description empty. The role is superseded by the one above it and repeating content across both positions looks like padding.

**‹Month Year› is the one blocker on this whole document.** It is also the answer to a question you will be asked in an interview, and "I don't know when I was promoted" is a bad answer.

---

## 7. Experience — Jio, position 2 (current)

| Field | Value |
|---|---|
| Title | `Software Development Engineer — Data Plane Stack` |
| Employment type | Full-time |
| Company | Jio Platforms Limited |
| Start | **‹Month Year›** (same date as position 1's end) |
| End | Present |
| Location | Gurugram, Haryana, India · On-site |

**Description (limit 2,000 characters):**

```
5G User Plane Function dataplane in C, DPDK and VPP. 4 NUMA nodes × 9 cores; 6–8 packet-processing workers per node at ~520K packets/sec each, against a 100 GbE line rate. Two-engineer team.

• Implemented a session-keyed partitioning redesign that pins all of a subscriber's 4G and 5G traffic to a single core, replacing flow-based distribution that split one session across cores and forced locking on shared session state — removing the lock from the packet path.

• Restructured a flat flow table into a two-level session→flow index (260K sessions × ~24 flows at test scale), cutting NIC steering rules ~24× — enough to fit them inside the card's memory budget and move packet-to-core steering out of software entirely.

• Built the logging and reporting layer of memory-leak instrumentation, gated to begin tracing only past a configured threshold so it added no cost to the packet path, which root-caused an out-of-memory crash that appeared only after weeks of uptime and could not be reproduced locally. Cause was timer-expiry paths never releasing memory; no memory-related crash has recurred since.

• Debugged silent packet drops, crashes and core-misdistribution during refactors using GDB and targeted instrumentation — including a memory read offset by one position that produced no crash and no diagnostic output — then validated each change through simulated traffic and lab canary. No change has been rolled back in three years.

• Benchmarked optimisation work to core saturation (VPP vectors/call = 256) at 260K sessions and 713-byte packets, contributing to a two-engineer effort that raised per-core throughput 2.3×, from 230K to 530K vector rate.
```

**Skills to attach to this position** (LinkedIn allows five, and they carry more weight than skills listed in isolation): `C` · `DPDK` · `Multithreading` · `Performance Tuning` · `Linux`

**Note the differences from your resume.** The GDB bullet is here and not on the resume — LinkedIn has room for it and no one-page constraint, and it is true. The "Designed"/"Productised" bullets from the target resume are **not** here, because they are not true yet. Do not import them from `sde2-target-resume.md`; that document describes February 2027.

---

## 8. Experience — Shiryam Technologies

| Field | Value |
|---|---|
| Title | `Software Engineering Intern` |
| Employment type | **Internship** |
| Company | Shiryam Technologies |
| Start | June 2022 |
| End | September 2022 |
| Location | *as applicable* · Remote or On-site |

**Description:**

```
Frontend development on a two-sided job portal serving both job seekers and hiring companies. Built and shipped the homepage and supporting features to production users, in React and Redux. Offered a pre-placement role at the end of the internship.
```

**Skills to attach:** `React.js` · `Redux` · `JavaScript`

**Three corrections here, all of which currently disagree with your resume or with reality:**

1. The title is an **internship**, not "Software Engineer". Set the employment type field to Internship as well — that field is separate and recruiters filter on it.
2. The end month is **September**, not August.
3. The company is **Shiryam Technologies**, not "Shiryam Technology".

Your old resume and your LinkedIn contradicted each other on all three. Whichever a recruiter reads second is the one that costs you.

---

## 9. Education

| Field | Value |
|---|---|
| School | National Institute of Technology, Hamirpur |
| Degree | Bachelor of Technology (B.Tech.) |
| Field of study | Electronics and Communication Engineering |
| Start | 2019 |
| End | 2023 |
| Grade | `CGPA 8.74 / 10` |
| Activities and societies | *leave blank* |
| Description | *leave blank* |

Note the spelling: **National Institute of Technology**, capital T. Your old resume had "National Institute of technology".

---

## 10. Licenses and certifications

**Recommendation: remove everything currently here, and add nothing.**

If the Andrew Ng / DeepLearning.AI machine-learning certificate is listed, take it down. This is the same call the roadmap makes for your resume (Phase 0), and the reasoning transfers: for a candidate positioning as a systems and backend engineer, an ML certificate with no ML artifact attached reads as unfocused rather than as breadth. It invites a question — "tell me about the ML work" — whose honest answer is "I watched the course," and that answer costs you more than the certificate earns.

Nothing else you hold belongs here. GATE is not a certification and is handled in Section 15.

---

## 11. Projects

LinkedIn's Projects section is genuinely useful for you, because it is where design ownership will eventually live. Right now it holds one honest entry.

**Project: Timetable Generator**

| Field | Value |
|---|---|
| Name | `Timetable Generator` |
| Dates | October 2022 – February 2023 |
| Associated with | National Institute of Technology, Hamirpur |
| URL | `https://github.com/RaoAbhimanyuYadav/timetable-generator-frontend` |

```
Constraint-driven scheduling tool that generates conflict-free timetables from course, faculty and room availability inputs. Django REST Framework backend with JWT authentication, React frontend. Built as a final-year project.
```

**Do not add the C++ game practice repositories** (Axe Game, Dapper Dasher, Classy Clash). They are a GameDev.tv beginner tutorial course followed along, and a recruiter who recognises the course reads them as filler. They were removed from your resume for the same reason.

---

## 12. Skills

The most mechanically important section on LinkedIn, because LinkedIn Recruiter searches it directly and filters on it. Order matters: the **top three are pinned** and display on your profile; the rest are searchable but not visible without a click.

**Pin these three, in this order:**

1. `C (Programming Language)`
2. `DPDK`
3. `Performance Tuning`

That trio is unusual enough to make you findable by exactly the people who should find you. Very few Indian engineers with three years' experience have DPDK on their profile, and a recruiter filling a dataplane, networking or low-latency role searches that term specifically.

**Full list — add all of these:**

*Languages and core*
`C (Programming Language)` · `C++` · `Python` · `Bash` · `Linux` · `Git` · `Data Structures` · `Algorithms`

*Systems and performance*
`DPDK` · `Vector Packet Processing (VPP)` · `Performance Tuning` · `Multithreading` · `Concurrent Programming` · `NUMA` · `Memory Management` · `Cache Optimization` · `Low-Level Programming` · `Systems Programming` · `Kernel Bypass Networking` · `Benchmarking`

*Debugging*
`GDB` · `Debugging` · `Troubleshooting` · `Code Review`

*Domain*
`Packet Processing` · `Network Programming` · `5G` · `Telecommunications` · `TCP/IP` · `Computer Networking`

That is 30. The cap is 50 and you should not reach it — every skill here is one an interviewer may select a question from, and unsupported density is the problem, not density.

**Delete these, all currently on your profile, none supportable:**

`Distributed Systems` · `Docker` · `CI/CD` · `SDN` · `DBMS` · `MySQL` · `REST APIs` · `Next.js` · `Node.js` · `Firebase` · `Tailwind CSS` · `Bootstrap` · `Material UI`

**On the ones you might argue about.** React and Redux are attached to the Shiryam position (Section 8), which is the honest place for them — that dates the claim to 2022 automatically. Do not list them as standalone skills, where they read as current. `C++` stays in the list but is not pinned and does not appear in your headline; your production work is C, and pairing them as equals invites a C++ interview you would not currently pass. `Distributed Systems` comes back at the month-6 checkpoint and not before.

---

## 13. Recommendations

You have none. Two are worth asking for, and the ask is easier than you think — nobody refuses this, and it does not signal that you are leaving if you frame it as a record rather than a reference.

**Ask your peer first**, since you review each other's code. Message template:

```
Hey — I'm tidying up my LinkedIn and realised I've got nothing on there from three years of work. Would you be up for writing a short recommendation? Happy to write you one too. If it helps, the things I'd point at are the session-keyed partitioning work and the flow table restructure — but write whatever you actually think.
```

**Then your lead**, if the relationship supports it. Same framing. If asking your lead feels risky because it hints at a job search, skip it — a single recommendation from a peer is enough, and Phase 6 of the roadmap will give you a better moment to ask, once you have delivered a design he reviewed.

**What not to do:** do not ask for endorsements en masse, and do not join endorsement-swap groups. Endorsement counts on skills you cannot defend are worse than no endorsements.

---

## 14. Courses

**Leave empty.** This section is for coursework and it reads as a fresher section on a three-year profile. Your DS&A, LLD and systems reading is real, but listing course names is the exact pattern — consumption without artifacts — that the roadmap exists to break. Publish a repository instead.

---

## 15. Honors and awards

**Leave empty.**

Two things you might be tempted to add, and why neither should go here:

**GATE 2025, score 560.** To a product-company recruiter this signals PSU and M.Tech intent, which is the opposite of the story this profile tells. It was removed from the target resume for the same reason. Keep the fact for conversation.

**A\* performance rating, three years running.** Literally true and materially misleading — roughly 80% of your L1 manager's team receives it. One question from an ex-Reliance interviewer exposes that, and the exposure damages every other claim on the profile. If it comes up in conversation, state it *including* the 80%; volunteering the qualifier is what makes you credible about everything else.

---

## 16. Volunteering, languages, organisations, patents, publications

**Volunteering:** add only if genuinely true and ongoing. Do not manufacture.

**Languages:** worth adding — `English (Professional working proficiency)` and `Hindi (Native or bilingual)`. Low value but costless and occasionally filtered on.

**Organisations, patents, publications, test scores, causes:** leave empty. Empty sections are invisible; thin sections are not.

---

## 17. Contact info

| Field | Value |
|---|---|
| Profile URL | `linkedin.com/in/rao-abhimanyu-yadav` — leave as is |
| Email | `raoyadavabhi@gmail.com` |
| Phone | `+91 76651 05149` — set visibility to **connections only** |
| Website | `https://github.com/RaoAbhimanyuYadav`, labelled **Portfolio** |
| Address | **remove it if present** |

Two deliberate calls. Your GitHub goes in the website field even though it is currently thin, because a recruiter will find it regardless and a linked profile looks more deliberate than a discovered one — and because at the month-4 checkpoint it becomes an asset. Your home address should not be on a public profile; it was removed from your resume for the same reason.

---

## 18. Activity and posting

You have essentially no activity. That is fine and normal, and you should not manufacture engagement by commenting "Great post!" on things — recruiters see your activity feed and it reads as noise.

What is worth doing, starting at the month-4 checkpoint: **one post per shipped project.** Three or four paragraphs on a decision you made and why, linked to the repository. Not a thread, not an infographic, not "excited to announce". Something like *"I benchmarked three threading models for a key-value cache and the one I expected to win didn't — here's what the numbers said."* Two of those over six months is enough, and they do more than a hundred comments.

---

## 19. Settings that matter

**Open to work → recruiters only.** Settings → Open to → "Finding a new job", and set **"Share with recruiters only"**, never "All LinkedIn members". The green #OpenToWork photo frame is public and visible to your colleagues and your lead. Do not use it while employed at Jio.

Set job titles to what you actually want — *Software Engineer, Backend Engineer, Systems Engineer, Software Development Engineer II* — and locations to Gurugram, Bengaluru, Hyderabad, Pune, and Remote as applicable.

**Caveat, stated plainly:** the recruiters-only setting is not a guarantee. LinkedIn attempts to hide it from recruiters at your own company, and the mechanism is imperfect. It is low risk, not zero risk. Turn it on when you are actually ready to move, which per the roadmap is week 8, not this week.

**Public profile visibility:** on, and set to show everything. Recruiters often view profiles logged out.

**Profile viewing options:** if you start browsing recruiter and company profiles, switch yourself to private mode first.

---

## 20. What changes at each roadmap checkpoint

Everything above is true today. These are the only additions, and each has the same unlock condition as its resume counterpart in `sde2-target-resume.md`: **the artifact must be public before the claim goes up.**

**Month 2 (≈ October 2026)** — after Phase 0 and Phase 1.
Add to Skills: `Valgrind`, `AddressSanitizer`, `perf`, `Profiling`, `Unit Testing`, `GoogleTest`. Fill in the promotion date in Sections 6 and 7. Everything quarantined in Section 21 is gone by now.

**Month 4 (≈ December 2026)** — after Phase 2 and most of Phase 3.
Add the key-value cache to **Projects** with its repository and design-document URLs. Pin it in **Featured** — this is the first time that section earns its place. Add to Skills: `PostgreSQL`, `Redis`, `Kafka`, `Docker`, `AWS`, `REST APIs`, `CI/CD` (all of which you may only add now that they are true — several are on the current deletion list precisely because they were claimed early). Rewrite the "currently broadening" paragraph in About into the past tense, with the cache named. Write the first post.

**Month 6 (≈ February 2027)** — after Phase 4.
Add the Raft store to Projects and Featured. **Re-add `Distributed Systems` to Skills** — earned, and only now. Consider repinning your top three to `C (Programming Language)` · `DPDK` · `Distributed Systems`, depending on whether you are targeting systems or backend roles. Update the headline to include C++ once two shipped C++ systems support it.

---

## 21. Deletion checklist — do this part first

These are live on your public profile right now. Every one of them is either fabricated, misattributed, or unsupported, and the profile is a public document that anyone can check.

- [ ] **"reducing CPU utilization by up to 50%"** — fabricated. Delete. There is no replacement figure.
- [ ] **"increasing packet throughput by 20%"** — fabricated. Replace with the attributed 2.3× in the Section 7 description.
- [ ] **The bullet on memory management, cache-aware optimisation, prefetching and streamlined code paths** — this is your lead's work. Delete it; do not reword it.
- [ ] **"Designed a session-affinity hashing mechanism"** — the design was your lead's. The Section 7 wording says *Implemented*.
- [ ] **"Drove the migration from global flow tables"** — overclaims, and it was not a migration. Section 7 says *Restructured*.
- [ ] **"Owned the design and implementation of a memory leak detection framework"** — you built the logging layer. Section 7 says so.
- [ ] **"root-cause analysis of production issues"** — you debug your own pre-ship changes. Reframed in Section 7.
- [ ] **`Distributed Systems`** in top skills and headline — unsupported until Phase 4.
- [ ] **`Docker`, `CI/CD`, `SDN`, `DBMS`, `MySQL`, `REST APIs`, `Next.js`, `Node.js`, `Firebase`, `Tailwind`, `Bootstrap`, `Material UI`** in skills — no evidence anywhere.
- [ ] **Shiryam:** title, end month and company name — three corrections, Section 8.
- [ ] **`C/C++`** in the headline — replaced.
- [ ] **ML certificate** in Licenses and certifications — Section 10.

**Why this list comes first even though it appears last.** Your resume is now honest and your LinkedIn is not. That gap is worse than either document would be alone: a recruiter who reads both sees a candidate whose claims change depending on which document you thought they would read. Until this checklist is finished, the rewritten resume is actively working against you.

Budget about ninety minutes. It is the highest-return ninety minutes available to you right now.

---

## 22. Final consistency check

Open the resume PDF and the profile side by side and verify these seven, which are the ones that most commonly drift:

1. Job title — `Software Development Engineer — Data Plane Stack` in both.
2. Jio start date — June 2023 in both.
3. Promotion date — the same ‹Month Year› in both, once you have it.
4. Shiryam — Intern, June–September 2022, Shiryam Technologies, in both.
5. Every number — 520K, 100 GbE, 260K, ~24, 24×, 256, 713, 2.3×, 230K→530K. Identical in both.
6. Team size — two engineers, in both. Not "small team", not "3-person team".
7. Zero claims in either document that do not appear in the other.

Then read the profile top to bottom once, out loud, as though you were an interviewer looking for something to challenge. Every sentence should be one you could defend for ten minutes. That is the standard, and after this rewrite it is a standard you actually meet.
