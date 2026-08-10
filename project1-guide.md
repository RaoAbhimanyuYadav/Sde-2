# Project 1 Build Guide: TCP Key-Value Cache in C++

> **How to use this guide.** This is a reference, not a tutorial. When you are stuck and do not know how to proceed, open this file. It tells you what decision to make, what the options are, and what "done" looks like for each stage. It does not give you the code — you write the code. Every design decision you make here becomes an interview answer you can defend because you actually made it.
>
> The goal is **design evidence**, not a working program. A working program with no decisions you can explain is worth less than a half-built program where you can say "I chose open addressing over chaining because at my load factor the cache miss cost of pointer chasing exceeded the probe cost, and I measured this." You cannot say that about code you copied.

---

## Section 0: What This Project Proves

You are building a Redis-like TCP key-value store in C++ to answer one question interviewers will ask: "Can you design and own a system from scratch?"

Your UPF work is L2 (implemented someone else's design). This project must be L1: you designed it, you made the trade-offs, you can justify every choice. That is what closes the design-ownership gap.

The four things this project demonstrates that your resume currently cannot:
1. You can design a concurrent server (threading model, I/O strategy)
2. You can make and justify data structure trade-offs under real load
3. You measure performance with the same rigour as your UPF work
4. You can write modern C++ (not just C)

---

## Section 1: What You Already Know (Skip These)

Your DPDK/VPP background covers a lot of ground that most candidates lack. Do not spend time on these.

**Hash tables and cache locality.** You already think about cache-line alignment, bucket layout, and the cost of pointer chasing. You know open addressing is more cache-friendly than chained hashing. Apply that directly.

**Lock contention analysis.** You already understand why shared-state locking under high concurrency kills throughput. You have measured this. The solution in this project (thread-per-core with partitioned state) is the same insight you applied to session-keyed partitioning in the UPF.

**Benchmarking methodology.** You know saturation curves, how to identify the bottleneck, and how to measure pps. The same methodology applies here — throughput (requests/sec), p50/p99/p999 latency, and a saturation point.

**NUMA and core affinity.** Thread-to-core pinning for Stage 7 is familiar territory. Skip any tutorial that explains what NUMA is.

**Memory management.** You know what a slab allocator is and why it outperforms malloc under high allocation rates. Start with malloc anyway (correctness first), then swap to slab if profiling shows malloc is the bottleneck.

**Profiling tools.** perf stat, perf record, flamegraphs — you have used these. Use them the same way here.

---

## Section 2: What You Need to Learn

Time budget: **2–3 weeks** to cover all four areas before starting real implementation. Do the learning spikes (Section 3) in parallel with this.

### A. BSD Sockets + TCP I/O (2–3 days)

DPDK bypasses the kernel entirely. BSD sockets go through the kernel network stack. The API is old but you must know it cold.

**Five calls you use constantly:**
- `socket(AF_INET, SOCK_STREAM, 0)` — creates a TCP socket fd
- `bind(fd, addr, addrlen)` — assigns a local port
- `listen(fd, backlog)` — marks fd as passive, sets accept queue depth
- `accept(fd, &addr, &addrlen)` — pops one connection from the queue, returns a new fd
- `recv(fd, buf, len, 0)` / `send(fd, buf, len, 0)` — read/write bytes

**The framing problem.** TCP is a byte stream, not a message stream. When a client sends `SET foo bar\r\n`, it may arrive in two recv calls: `SET foo` then ` bar\r\n`. Your code must accumulate bytes in a per-connection buffer until a full message is parseable. This is the most common bug in first TCP servers.

**Non-blocking mode.** Call `fcntl(fd, F_SETFL, O_NONBLOCK)` after creating the fd, or use `accept4()` with `SOCK_NONBLOCK`. When no data is available, `recv` returns `-1` with `errno == EAGAIN`. This is NOT an error — it means "no data right now, come back later." You will confuse this with a real error at least once. Put a comment in your read loop explicitly stating this.

**Socket options you must set:**
- `SO_REUSEADDR` on the listen socket — allows fast restart without waiting for TIME_WAIT
- `TCP_NODELAY` on every accepted client fd — disables Nagle's algorithm (~40ms batching delay). Without this, latency benchmarks will look catastrophically bad.
- `SO_REUSEPORT` in Stage 7 — allows multiple sockets on the same port (the thread-per-core trick)

**SIGPIPE.** Writing to a socket whose remote end has closed sends SIGPIPE to your process, terminating it by default. Call `signal(SIGPIPE, SIG_IGN)` at startup, then check `send` return values manually for `-1`.

---

### B. epoll Event Loop (2–3 days)

epoll monitors many file descriptors simultaneously and blocks until one is ready. Think of it as a blocking alternative to DPDK's busy-poll. DPDK spins a core at full speed calling `rte_eth_rx_burst`. epoll sleeps the thread until data arrives — correct for a server where most connections are idle.

**Three calls:**
- `epoll_create1(0)` — creates an epoll instance, returns an fd
- `epoll_ctl(epoll_fd, EPOLL_CTL_ADD/MOD/DEL, target_fd, &event)` — register, modify, or remove a fd
- `epoll_wait(epoll_fd, events, maxevents, timeout_ms)` — block until events, returns count

**Events you care about:**
- `EPOLLIN` — fd has data to read (or a new connection on a listen socket)
- `EPOLLOUT` — fd can accept more data to send (only register when you have unsent data in your write buffer)
- `EPOLLERR` / `EPOLLHUP` — error or hangup; close and clean up the fd unconditionally

**Edge-triggered (ET) vs level-triggered (LT).** Default is LT: epoll_wait keeps reporting a fd readable until you drain all data. ET (`| EPOLLET`): fires only on state transitions (empty→has-data). ET is more efficient but requires you to loop recv until `EAGAIN` on every event. Read once per ET event and you silently miss data. Use ET and always drain to EAGAIN.

**The data pointer.** Set `epoll_event.data.ptr` to a pointer to your `Connection` struct when registering. When epoll_wait returns an event, cast `events[i].data.ptr` back to `Connection*`. This is how "fd is ready" maps to "which connection state."

**Always EPOLL_CTL_DEL before close.** Call `epoll_ctl(epoll_fd, EPOLL_CTL_DEL, fd, NULL)` before `close(fd)` and before freeing the Connection pointer. Prevents use-after-free when the freed pointer is still stored in epoll's internal table.

---

### C. Modern C++ You Actually Need (3–4 days)

You write C. C++ is not "C with classes." These specific features matter for this project:

**`std::string_view`** — a non-owning reference to a string (pointer + length). Use this in your RESP parser to slice into the read buffer without copying. Zero-copy parsing is the same idea as pointing into an mbuf.

**`std::unique_ptr<T>`** — RAII ownership. `unique_ptr<Connection>` owns the Connection and frees it when it goes out of scope. No `free()` calls, no leaks. Rule: if you are calling `new`, ask whether `make_unique` works instead.

**`std::unordered_map<K,V>`** — the standard hash map. Chained (linked list per bucket), so each lookup is one indirection into the heap per probe. Know its internals: bucket array, per-bucket list, load factor (default 1.0), rehash threshold. You will replace this with an open-addressing table in Stage 5.

**`std::optional<T>`** — a value that may or may not be present. Use for key lookup results (`optional<string>` instead of a sentinel empty string or a bool out-parameter). Cleaner than the C pattern.

**Move semantics.** When you write `store.insert(key, std::move(value))`, you transfer ownership of `value` into the store without copying the bytes. Matters for large values. You do not need to deeply understand move semantics — knowing that `std::move` triggers the move constructor and avoids a copy is enough.

**What you do NOT need for this project:** templates beyond `vector<T>` and `unordered_map<K,V>`, coroutines, concepts, template metaprogramming, inheritance hierarchies. Keep the C++ surface area small.

---

### D. Build Tooling (1 day)

**CMake basics.** You need just enough to have a real build system:
- `cmake_minimum_required(VERSION 3.20)`
- `project(kvcache CXX)`
- `add_executable(kvcache src/main.cpp src/server.cpp ...)`
- `target_compile_options(kvcache PRIVATE -Wall -Wextra -O2)`
- `target_compile_options(kvcache_test PRIVATE -fsanitize=address,undefined)`
- `target_link_options(kvcache_test PRIVATE -fsanitize=address,undefined)`
- `FetchContent` to pull GoogleTest automatically (no manual install)

**Compiler flags you must use in Debug:**
- `-fsanitize=address,undefined` (ASan + UBSan) — catches heap overflows, use-after-free, integer overflow
- `-g` — debug symbols
- Never ship benchmarks compiled with sanitizers; they add 2–5× overhead

**GoogleTest.** Two macros cover 90% of what you need:
- `TEST(SuiteName, TestName) { ... }` — a test case
- `EXPECT_EQ(a, b)` / `ASSERT_EQ(a, b)` — EXPECT continues on failure, ASSERT stops

**perf and ASan output.** You already know perf. ASan output format: `==12345==ERROR: AddressSanitizer: heap-use-after-free`. The stack trace points directly at the line. Fix the first error before running again — later errors are often caused by the first.

---

## Section 3: Learning Spikes (Throwaway Code Before the Real Project)

A learning spike is code you write to understand a concept, not code that becomes part of the project. Keep spikes in a separate `spikes/` directory and never import them into `src/`. The value is the learning, not the output.

**Spike 1: Blocking TCP echo server (~50 lines, C++, 1 day)**

Goal: understand the socket API in its simplest form.

Build a server that accepts one connection, reads whatever the client sends, and echoes it back verbatim. No parsing, no commands, just bytes in → bytes out.

`socket → setsockopt(SO_REUSEADDR) → bind → listen → accept → loop: recv → send`

Test it with `nc localhost 9999`. Type text, see it echoed. Then open a second `nc` — notice the server ignores it entirely (it blocks on the first connection). Observe and understand why.

This is throwaway. Do not polish it.

**Spike 2: Non-blocking epoll echo server (~80 lines, C++, 2 days)**

Goal: understand the event loop and the EAGAIN pattern.

Take Spike 1. Make all fds non-blocking. Add an epoll loop: register the listen fd, accept and register client fds, handle EPOLLIN by looping recv until EAGAIN, handle EPOLLOUT by flushing a write buffer.

Deliberate experiment to run: send a 1 MB message to the server. Does send() accept all of it at once? What happens when the TCP send buffer fills? You should see `send` return a short count — implement the write buffer and EPOLLOUT path to handle this.

Open 100 concurrent `nc` connections. They should all echo correctly.

**Spike 3: RESP parser (standalone, no server, ~60 lines + tests, 1–2 days)**

Goal: parse the Redis wire protocol correctly before wiring it into the server.

The RESP format you need to handle:
- Simple string: `+OK\r\n`
- Error: `-ERR unknown command\r\n`
- Integer: `:42\r\n`
- Bulk string: `$5\r\nhello\r\n` (length prefix, then bytes, then `\r\n`)
- Array: `*3\r\n$3\r\nSET\r\n$3\r\nfoo\r\n$3\r\nbar\r\n` (count prefix, then N elements)

Write unit tests for each type. Then write a test that feeds the parser incomplete data: pass the first half of an array message, verify it returns "incomplete," then pass the second half, verify it returns the full command. This test directly validates your handling of the TCP framing problem.

**Spike 4: CMake + GoogleTest hello world (half a day)**

Goal: tooling confidence before the real project.

Create a minimal repo: `CMakeLists.txt` that fetches GoogleTest via FetchContent, one source file, one test file with a single `TEST()`. Run `cmake -B build && cmake --build build && ctest --test-dir build`. Make it pass. This is the skeleton your real project will start from.

Do all four spikes before writing a single line of the real implementation. The spikes take 5–7 days total. This is not wasted time — it prevents the most common failure mode: starting the real project without understanding the tools and discovering a fundamental gap at Stage 3.

---

## Section 4: The Design Document (Mandatory Gate)

**Write this document before writing any implementation code.**

This is the most important rule in this guide. The design document is not busywork. It is the primary interview artifact — you will be asked "walk me through your design decisions" in every systems interview. If you built the system without making explicit decisions, you have nothing to walk through.

The document should be a markdown file in your repo: `docs/design.md`. It must answer the following six decisions. For each one, state which option you chose, why you rejected the others, and what the measurable trade-off is.

---

### Design Decision 1: Threading Model

You have three real options:

**Option A — Single event loop (one thread, one epoll)**
One thread handles all connections. All state is single-threaded; no locks needed.
- Throughput ceiling: roughly 200–500K rps on modern hardware (one core)
- Latency: excellent (no lock contention)
- Complexity: lowest
- Start here. Build Option A first.

**Option B — Thread-per-core with SO_REUSEPORT**
N threads, each with its own listen socket and epoll loop. The kernel load-balances new connections across threads. Each thread owns a private hash table with no sharing.
- Throughput: roughly linear with core count
- No mutexes on the data path; partitioned by connection
- Trade-off: two clients hitting the same logical key can land on different threads and see different values. This is a documented scope limitation.
- **This is the same insight as your UPF session-keyed partitioning work.** Session = connection. Partition by connection → eliminate cross-core locking → no synchronization overhead on the critical path. Your design document should state this explicitly. It is the strongest signal you can send in a systems interview.

**Option C — Acceptor thread + worker pool**
One thread accepts connections and dispatches them to a pool via a shared queue. Adds a lock on the dispatch queue; questionable gain vs. Option B.

**Recommendation:** Build Option A first (correctness). Extend to Option B in Stage 7. Document both in the design doc.

---

### Design Decision 2: Protocol

**Use RESP (Redis Serialization Protocol).**

Reason: `redis-benchmark` and `redis-cli` both speak RESP natively. You get an industry-standard load generator for free, and you can compare your throughput and latency directly against real Redis on the same hardware. That comparison — "my implementation achieves X% of Redis throughput" — is a concrete, credible benchmark result.

RESP message types you must implement:
- Simple string: `+OK\r\n`
- Error: `-ERR message\r\n`
- Bulk string: `$N\r\n<N bytes>\r\n` (used for key and value data)
- Array: `*N\r\n` followed by N elements (used for commands: `*3\r\n$3\r\nSET\r\n$3\r\nfoo\r\n$3\r\nbar\r\n`)
- Null bulk string: `$-1\r\n` (the response for a GET on a missing key)

Commands to implement: `PING`, `GET`, `SET` (with optional `PX milliseconds` and `EX seconds`), `DEL`, `EXISTS`.

---

### Design Decision 3: Hash Table

**Option A — `std::unordered_map<std::string, Entry>`**
Use this first. It is correct, debuggable, and lets you focus on the server logic. Know its internals: bucket array of linked lists, default load factor 1.0, rehash when load factor exceeded, each lookup is one indirection into the heap per bucket chain.

**Option B — Open-addressing (linear probing or Robin Hood hashing)**
Contiguous array of (key, value, metadata) slots. Better cache behaviour: a probe sequence hits adjacent cache lines. No heap allocation per entry beyond the table itself.
- Robin Hood: on insertion, if the new key has a longer probe distance than the existing key at that slot, swap them. Keeps probe distances short and uniform.
- Must handle: tombstones for deletion (or backward shift deletion), load factor threshold (~0.7), resize.

**When to switch.** Build with `std::unordered_map` first (Stage 2). After establishing a benchmark baseline (Stage 4), run `perf record` under load. If the flamegraph shows significant time in allocator functions or cache miss stalls on the map traversal, implement Option B and re-benchmark. The performance delta is your measured result.

Document in `design.md`: what load factor you use, what your probe sequence is, how you handle deletion.

---

### Design Decision 4: Memory Management

**Start with malloc (`new`/`delete` or `std::string`).**

Correctness first. You know from DPDK that arena allocators and memory pools outperform general-purpose malloc under high allocation rates. But you must measure before optimising, or you will spend a week on an allocator that isn't actually the bottleneck.

After your benchmark baseline exists (Stage 4), run perf under load. If `malloc` appears in the flamegraph, consider:
- **Per-size-class slab allocator:** pre-allocated blocks of fixed sizes (e.g. 64B, 128B, 256B, 1KB). No fragmentation, O(1) alloc/free. Complexity: you must handle values that exceed your largest size class.
- **Arena allocator per connection:** allocate a large slab for each connection's working memory, free it all on disconnect. Simple but wastes memory for long-lived connections.

Document which strategy you chose and what the profiling showed. "I profiled and found malloc was not the bottleneck, so I kept it" is a valid and credible answer.

---

### Design Decision 5: Eviction Policy

When the key store exceeds a configured memory limit, you must evict keys. Three options:

**No eviction (reject SET when full).** Simplest. Return an error when at capacity. Implement this first.

**Exact LRU (doubly-linked list + hash map).** Maintain a doubly-linked list ordered by recency. On GET, move the accessed node to the head. On eviction, remove from the tail. O(1) get and evict. This is the textbook LRU implementation. The memory overhead is two pointers per entry.

**Approximate LRU (Redis 3.0+ approach).** On eviction, randomly sample N keys (Redis uses N=5 by default) and evict the least-recently-used among the sample. Far simpler to implement — no linked list, just a last-accessed timestamp per entry. Accuracy is high enough in practice. This is what Redis actually ships.

**Recommendation:** No eviction first, then approximate LRU. Document the trade-off in `design.md`.

---

### Design Decision 6: Expiry

**Lazy expiry (mandatory):** on every GET and SET, check if the key has expired. If yes, delete it and return nil/overwrite. Zero background overhead. Downside: expired keys accumulate memory until someone looks them up.

**Periodic expiry (important addition):** once per N milliseconds (Redis uses ~100ms), sample M random keys from the store and delete any that are expired. This reclaims memory from keys no one is reading.

Implement lazy expiry in Stage 2. Add periodic expiry in Stage 6 by firing a timer event in the epoll loop (pass a timeout of 100 to `epoll_wait` as a fallback when no events arrive).

Document in `design.md`: your periodic sweep frequency, sample size, and why those values.

---

**Before writing any code:** your `docs/design.md` must answer all six decisions above. A paragraph per decision, one option chosen, the others briefly rejected with one sentence each. Time budget: 2–3 days. This document will be read by interviewers. Write it as if explaining to a senior engineer who will push back on every choice.

---

## Section 5: Implementation Stages

Each stage ends with a **milestone artifact** — something concrete that either exists or does not. "I think I completed this" does not count. The artifact counts.

---

### Stage 0: Environment and CI (2 days)

**Goal:** green CI job; nothing else.

- Set up the repo with this layout: `src/`, `tests/`, `docs/design.md` (stub), `spikes/`, `benchmarks/`
- `CMakeLists.txt` with two targets: `kvcache` (Release, `-O2`) and `kvcache_test` (Debug, `-fsanitize=address,undefined -g`)
- GoogleTest via FetchContent (runs automatically on `cmake --build`)
- One smoke test: `TEST(Env, SanityCheck) { EXPECT_EQ(1 + 1, 2); }` — exists only to confirm the build works
- GitHub Actions workflow (or a local `Makefile ci` target): checkout → cmake → build → ctest
- A `README.md` with build instructions that work on a fresh clone

**Milestone artifact:** `README.md` with build + test instructions that execute cleanly.

---

### Stage 1: Blocking Single-Client Server (3 days)

**Goal:** `redis-cli` can connect and get a response. One client at a time.

This is a deliberately crippled server — no epoll, no concurrency. Its only purpose is to let you wire up the RESP parser and command handler before adding event-loop complexity.

Steps, in order:
1. Blocking accept loop: `socket → setsockopt → bind → listen → accept → loop: recv → send`
2. Hardcode every response to `+PONG\r\n`. Test: `redis-cli -p 6379 ping` → `PONG`
3. Plug in your RESP parser (from Spike 3). Parse incoming bytes. Print the command to stdout.
4. Add a stub command handler: `PING → +PONG\r\n`, `SET → +OK\r\n`, `GET → $-1\r\n` (nil)
5. Test: `redis-cli -p 6379 set foo bar` → `OK`. `redis-cli -p 6379 get foo` → `(nil)`. These are stubs; correctness of GET response shape matters more than the value.

Do not make the fd non-blocking yet. Do not add epoll yet. One client, blocking. Keep it simple.

**Milestone artifact:** `redis-cli -p 6379 ping` returns `PONG`, `set foo bar` returns `OK`, `get foo` returns `(nil)`.

---

### Stage 2: In-Memory Store (3–4 days)

**Goal:** GET/SET/DEL/EXISTS work correctly, verified by unit tests running under ASan.

1. Create a `Store` class (or struct) in `src/store.h` / `src/store.cpp`
2. Internal state: `std::unordered_map<std::string, Entry>` where `Entry` holds the value string and an optional expiry timestamp (`std::optional<std::chrono::steady_clock::time_point>`)
3. Methods: `set(key, value, optional_ttl_ms)`, `get(key) → optional<string>`, `del(key) → bool`, `exists(key) → bool`
4. Lazy expiry: in `get()`, check if the entry has expired. If yes, erase it and return nullopt.
5. Wire the real Store into your Stage 1 blocking server, replacing the stubs
6. Write unit tests in `tests/store_test.cpp`:
   - set + get returns value
   - set + del + get returns nullopt
   - set with PX 50 + sleep 100ms + get returns nullopt (lazy expiry)
   - overwrite: set key twice, get returns second value
   - exists: true for present key, false for absent
   - at minimum 15–20 tests total

Run: `cmake --build build && ctest --test-dir build` under ASan. All tests must pass with zero sanitizer errors.

**Milestone artifact:** 15+ unit tests passing, zero ASan/UBSan errors.

---

### Stage 3: Event Loop — Multiple Concurrent Clients (3–4 days)

**Goal:** 10 concurrent `redis-cli` connections all working simultaneously.

This is the hardest stage. Take it one step at a time.

1. **Make all fds non-blocking.** Use `accept4(listen_fd, &addr, &addrlen, SOCK_NONBLOCK)` to get non-blocking client fds directly. Make the listen fd non-blocking too.

2. **Define a `Connection` struct.** It holds: `int fd`, `std::string read_buf`, `std::string write_buf`. The read_buf accumulates bytes until a full RESP command is parseable. The write_buf holds bytes waiting to be sent.

3. **Create the epoll loop.** Register the listen fd with `EPOLLIN | EPOLLET`. The main loop calls `epoll_wait`, then handles each ready event:
   - If the event is on the listen fd: call `accept4` in a loop until it returns `EAGAIN` (may be multiple new connections per event). For each new connection fd, create a `Connection`, set `EPOLLIN | EPOLLET`, store `conn_ptr` in `epoll_event.data.ptr`.
   - If the event is `EPOLLIN` on a client fd: loop `recv` into `read_buf` until EAGAIN. After each recv, try to parse a complete command from `read_buf`. If a full command is available, dispatch to the Store, append the response to `write_buf`, try to flush `write_buf` with `send`.
   - If the event is `EPOLLOUT` on a client fd: flush `write_buf` with send. If write_buf becomes empty, call `epoll_ctl(MOD, EPOLLIN | EPOLLET)` to deregister EPOLLOUT (you only want EPOLLOUT active when you have data to send).
   - If the event is `EPOLLERR` or `EPOLLHUP`: close and clean up.

4. **The write path.** After dispatching a command and appending to `write_buf`, try `send`. If send returns fewer bytes than `write_buf.size()`, erase the sent prefix from `write_buf`, register `EPOLLOUT`, and flush the rest when EPOLLOUT fires. If send returns -1 with EAGAIN, register EPOLLOUT and come back later. If send succeeds fully, write_buf is empty, do not register EPOLLOUT.

5. **Cleanup.** On `recv == 0` (client disconnect) or on EPOLLHUP: call `epoll_ctl(DEL)`, then `close(fd)`, then delete the Connection. The order matters — DEL before close before free.

**What will go wrong and how to fix it:**
- Commands arriving split across multiple recv calls: your RESP parser must handle this by returning "incomplete" and waiting for more bytes in read_buf.
- `recv` returning 0 interpreted as EAGAIN: `recv == 0` means disconnect, not "no data". Handle it separately before checking errno.
- Forgetting to drain the accept fd to EAGAIN: one accept per EPOLLIN event on a busy server will fall behind. Loop until EAGAIN.

**Milestone artifact:** 10 concurrent `redis-cli` connections, each running `ping`, `set`, `get` commands — all returning correct responses simultaneously.

---

### Stage 4: Benchmark Harness and Baseline (2–3 days)

**Goal:** a committed benchmark baseline you will cite in interviews.

This stage happens before any optimisation. You cannot optimise what you have not measured, and you cannot claim an improvement without a baseline.

1. **Install `redis-benchmark`** (ships with Redis: `sudo apt install redis-tools`, or compile from source).

2. **Run the baseline benchmark:**
   ```
   redis-benchmark -h 127.0.0.1 -p 6379 -n 200000 -c 50 -t get,set --csv
   ```
   Record the output: total rps for GET, total rps for SET, p50 and p99 latency in milliseconds.

3. **Run the same benchmark against real Redis on the same machine:**
   Start `redis-server` on port 6380 and run the identical benchmark. Record the same numbers. This gives you a comparison: "my implementation achieves X% of Redis throughput at this stage."

4. **Commit `benchmarks/baseline.txt`** with all four numbers (your GET rps, SET rps, p99, and Redis comparison). This file will be updated at each optimisation stage.

5. **CI benchmark gate.** Add a shell script `benchmarks/ci_check.sh` that runs a shorter benchmark (`-n 10000 -c 10`) and fails if GET throughput drops below 80% of the baseline. This prevents unnoticed regressions. Wire it into your CI job.

**Milestone artifact:** `benchmarks/baseline.txt` committed. CI gate passing.

---

### Stage 5: Hash Table Optimisation (4–5 days, conditional)

**Do this stage only if:** `perf record` under load shows significant time in `operator new`, `operator delete`, or cache miss stalls inside `unordered_map` lookup. If malloc is not in the flamegraph, skip this stage and document why.

**Goal:** replace `std::unordered_map` with an open-addressing hash table, measure the delta.

1. Create `src/hashtable.h` with the same interface as your Store's get/set/del methods. Do not modify the Store yet — implement and test the new table in isolation.
2. Use linear probing or Robin Hood hashing. Robin Hood: on insertion, if the current slot's entry has a shorter probe distance than the inserting entry, swap them. Keeps max probe distance low.
3. Load factor threshold: 0.7. Resize to 2× when exceeded (same as most STL implementations).
4. Deletion with tombstones: mark deleted slots with a sentinel, skip them during lookup. OR use backward-shift deletion (shift entries back when a slot is deleted, no tombstones needed — slightly more complex but avoids tombstone accumulation on mixed write workloads).
5. Write the same unit tests from Stage 2 against your new table. All must pass.
6. Swap the Store to use your table. Re-run `redis-benchmark`. Record new numbers in `benchmarks/baseline.txt`.

**What to document in `design.md`:** load factor threshold, probe sequence, deletion strategy, and the perf evidence that motivated the change (or evidence that it was not needed).

**Milestone artifact:** updated `benchmarks/baseline.txt` with before/after comparison.

---

### Stage 6: Expiry Cleanup (2 days)

**Goal:** memory is reclaimed from expired keys even when nobody reads them.

Lazy expiry (Stage 2) is already in place. Add periodic expiry:

1. Pass a timeout of `100` ms to `epoll_wait`. When `epoll_wait` returns 0 (timeout, no events), run the expiry sweep.
2. The sweep: sample min(20, store.size()) random keys. For each, check if expired. Delete expired ones.
3. Stop the sweep early if you deleted at least 25% of the sampled keys (Redis heuristic: if many expired keys exist, sweep again next tick). Otherwise wait 100ms.
4. Unit test: insert 1000 keys with a 50ms TTL. Wait 300ms without any GET calls. Verify `store.size()` has decreased. (Use `std::this_thread::sleep_for` in the test.)

**Milestone artifact:** expiry unit test passing, description added to `README.md`.

---

### Stage 7: Thread-per-Core (5–7 days)

**Goal:** throughput scales linearly with core count. No mutexes on the data path.

This is the most intellectually interesting stage. The central insight: if each thread owns its own Store and handles its own connections from a private listen socket, there is no shared state to lock. The kernel partitions new connections across threads via SO_REUSEPORT.

This is the same reasoning as session-keyed partitioning in your UPF work: route sessions to a fixed core, eliminate cross-core coordination. Different mechanism (SO_REUSEPORT vs NIC steering rules), same principle.

1. **Wrap each thread's state** into a `Worker` struct: one listen socket fd (with `SO_REUSEPORT`), one epoll fd, one `Store` instance, one map of `Connection` pointers.
2. **Spawn N threads** (start with 2, then test with hardware thread count). Each thread calls the same event loop function from Stage 3, using its own `Worker` state.
3. All listen sockets bind to the same port with `SO_REUSEPORT`. The kernel distributes new connections across them. No acceptor thread, no shared queue.
4. **Run the benchmark:** `redis-benchmark -h 127.0.0.1 -p 6379 -n 500000 -c 100 -t get,set`. Record N=1, N=2, N=4. Plot the scaling curve. Ideally you see near-linear throughput growth.
5. **Document the trade-off explicitly in `design.md`:** two clients hitting the same key but landing on different threads will see different values. This is a documented scope limitation, not a bug. The partition is by connection, not by key.

**What will go wrong:**
- Forgetting to set `SO_REUSEPORT` on each socket (only `SO_REUSEADDR` is not enough)
- Thread sanitizer (TSan) complaints: run with `-fsanitize=thread` to verify no actual data races
- Connection count not distributing evenly: this is a kernel scheduling detail, acceptable

**Milestone artifact:** `benchmarks/baseline.txt` updated with per-thread scaling data. TSan clean.

---

### Stage 8: Hardening and Write-Up (3–4 days)

**Goal:** the server survives adversarial inputs and a complete write-up exists for interviewers to read.

1. **ASan + UBSan under load.** Run `redis-benchmark` with the debug build. Zero errors.
2. **Fuzz the RESP parser.** Generate random byte sequences (lengths 1–1000, random bytes) and feed them into your parser. The server must not crash or assert. It may return parse errors, but it may not segfault or corrupt memory.
3. **Slow client test.** Connect with `nc`, send one byte per second. The server must not hang or leak the connection. Your read loop reads what is available and returns to epoll — it should naturally handle this.
4. **Large value test.** Send a 1 MB value. Verify it is stored and retrieved correctly. Verify the write path handles the partial-send case.
5. **Write `docs/writeup.md`.** Sections: motivation, design decisions summary (link to `design.md`), benchmark results table (all stages), what you would do with more time (LRU eviction detail, persistence, clustering). This is the document you email to an interviewer after a system design conversation.

**Milestone artifact:** `docs/writeup.md` committed. Zero ASan/UBSan errors under `redis-benchmark` load.

---

## Section 6: Troubleshooting Reference

When something is broken and you do not know why, find the symptom below. These are the actual causes — not guesses.

**`recv` returns 0.**
The client closed the connection (clean TCP close). Call `epoll_ctl(DEL)`, `close(fd)`, delete the Connection. This is NOT an error.

**`recv` returns -1, errno is EAGAIN or EWOULDBLOCK.**
No data available right now. Return to epoll_wait. This is NOT an error. It is the expected signal for a non-blocking fd that has been drained.

**`send` returns -1, errno is EPIPE, or you receive SIGPIPE.**
Client closed the connection while you were writing. You already suppressed SIGPIPE at startup (if not, add `signal(SIGPIPE, SIG_IGN)` immediately). Check `send` return value, treat -1 as disconnect.

**`send` returns fewer bytes than you requested.**
The kernel's TCP send buffer is full. Erase the sent prefix from `write_buf`, register `EPOLLOUT` via `epoll_ctl(MOD)`, and flush the rest when EPOLLOUT fires. This is the partial-write path.

**Some clients hang after sending a command — server does not respond.**
Cause 1: `write_buf` has data but EPOLLOUT was never registered — response is stuck in the buffer.
Cause 2: RESP parser returned "incomplete" but you discarded the bytes instead of leaving them in `read_buf`.
Cause 3: You are using edge-triggered epoll and not draining `recv` to EAGAIN — data is waiting in the kernel but you are not calling recv again.

**Commands arrive split across multiple recv calls — parser fails.**
Expected. TCP delivers bytes, not messages. Your parser must return one of three states: Complete (a full command was parsed, advance read_buf by N bytes), Incomplete (wait for more data, do not advance), Error (malformed input, close the connection). Re-check that you are leaving unparsed bytes in read_buf rather than discarding them.

**Throughput is low even on fast hardware.**
Cause 1: `TCP_NODELAY` not set on client fds — Nagle batches small writes, adding ~40ms per response. Set it immediately after `accept4`.
Cause 2: Benchmarking with `-c 1` (one connection, sequential requests). Use `-c 50` or more to saturate the server.
Cause 3: Benchmarking with the ASan build. Sanitizers add 2–5× overhead. Benchmark with Release build only.
Cause 4: Not profiled. Run `perf stat` and look at IPC, cache miss rate, and syscall frequency before optimising anything.

**`TIME_WAIT` exhaustion — redis-benchmark fails to connect.**
Short-lived connections fill the TIME_WAIT table. Use `redis-benchmark --keepalive 1` (the default — check you are not passing `--keepalive 0`). Also ensure `SO_REUSEADDR` is set on the listen socket.

**`epoll_wait` keeps returning EPOLLIN for the same fd even though you handled it.**
You are using level-triggered epoll and there is still data in the kernel buffer. Drain to EAGAIN in your read loop. Alternatively, switch to edge-triggered and drain on every event.

**`epoll_wait` returns `EPOLLERR` or `EPOLLHUP`.**
Error condition on the fd, regardless of what EPOLLIN or EPOLLOUT say. Close the fd and clean up the Connection unconditionally.

**ASan reports heap-use-after-free in the Connection destructor or epoll handler.**
You freed the `Connection*` before calling `epoll_ctl(DEL)`. The freed pointer was still stored in `epoll_event.data.ptr`. Correct order: DEL from epoll → close fd → delete Connection.

**TSan (Stage 7) reports a data race on the Store.**
You are sharing a Store between threads. Each thread must have its own Store instance — verify that `Worker` structs are not sharing a pointer to a common Store.

**`bind` fails with "Address already in use" after restarting the server.**
The previous process left a socket in TIME_WAIT. Fix: set `SO_REUSEADDR` on the listen socket before calling `bind`. If already set, wait a few seconds (TIME_WAIT typically lasts 60 seconds on Linux).

---

## Section 7: Scope Discipline

**Before adding any feature, ask:** is this required for the benchmark to run and for the design document to be credible? If no, do not build it.

**Out of scope — do not build, do not start, do not prototype:**
- Persistence (RDB snapshots, AOF log)
- Replication or leader/follower
- TLS or AUTH
- Pub/Sub or Streams
- Transactions (MULTI/EXEC/DISCARD)
- Lua scripting
- Cluster mode or consistent hashing across nodes
- More than six commands: `PING`, `GET`, `SET`, `DEL`, `EXISTS`, `TTL`
- HTTP or non-RESP protocol

**In scope:**
- `GET`, `SET` (with `PX` and `EX`), `DEL`, `EXISTS`, `PING`, and optionally `TTL`
- Single-node, single-machine
- Memory limit + eviction (Stage 6)
- Expiry (Stage 2 + Stage 6)
- Concurrent clients via epoll (Stage 3)
- Thread-per-core (Stage 7)
- Benchmark suite + CI gate (Stage 4)
- Design document + write-up (Sections 4 and Stage 8)

Scope creep is the number one reason side projects stall. When you find yourself thinking "it would be cool to add persistence," add a one-line note to `docs/writeup.md` under "Future work" and stop. The cost of adding persistence is 2–4 weeks. The value to the interview is near zero compared to finishing the benchmark and write-up.

---

## Section 8: Interview Readiness Checkpoints

After each stage, you should be able to answer the following questions cold — without notes.

**After Stage 2 (correctness):**
- What is the TCP framing problem? How does your RESP parser handle a command that arrives in two separate recv calls?
- How does lazy expiry work? What is its memory growth failure mode, and how does periodic expiry address it?
- What is the worst-case time complexity of a GET in your hash table? Why?

**After Stage 3 (event loop):**
- Why use non-blocking I/O on a single-threaded server? What happens if one client blocks?
- What is edge-triggered epoll? What specific bug appears when you read once per event instead of draining to EAGAIN?
- Walk me through the lifecycle of a single SET command from the moment bytes arrive on the socket to the moment `+OK\r\n` is sent back.

**After Stage 4 (benchmarks):**
- What throughput does your server achieve for GET? For SET? What is the p99 latency?
- How does that compare to real Redis on the same hardware?
- What is your CI benchmark gate and why does it matter?
- What does `perf stat` show as the dominant cost?

**After Stage 5 (hash table, if built):**
- What is Robin Hood hashing? Why does it improve average probe distance vs. naive linear probing?
- What is a tombstone? What problem does backward-shift deletion solve?
- What did profiling show before and after the swap?

**After Stage 7 (thread-per-core):**
- How does `SO_REUSEPORT` work? Who decides which thread handles a new connection?
- Why does thread-per-core eliminate locking on the data path? What invariant makes it safe?
- How is this the same design insight as session-keyed partitioning in your UPF work? State the analogy explicitly.
- What is the trade-off? (Two clients can hit the same key from different threads and see different values.)
- Why did you choose this over a global RW-locked store or a striped mutex approach?

**The meta-question you will always get:** "You said you built a Redis-like cache. Walk me through the most interesting design decision you made." The answer is the threading model, the SO_REUSEPORT insight, and the direct connection to your production UPF work. That answer is unique to you. Nobody else in the interview pool has it.

---

*End of guide. When stuck: read the relevant stage, check the troubleshooting section, then ask a specific question with the specific error message or behaviour you are seeing.*
