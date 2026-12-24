---
name: recommendConcurrency
description: Analyzes Go workspaces or files for concurrency issues, lock contention, cacheline false-sharing, and syscall oversubscription, and provides silicon-profile-gated lock-free recommendations based on sovereign 00ulib/substrate/concurrency patterns.
user_invocable: true
arguments:
  - name: targets
    description: Comma-separated or space-separated list of workspace names or directories to analyze (e.g. 'vkey-git, hydration, adaptivelock')
    required: true
  - name: files
    description: Optional specific list of Go file paths to restrict analysis to
    required: false
  - name: interactive
    description: Set to true if workspaces interact and should be analyzed for cross-workspace locking dependencies
    required: false
    default: "false"
  - name: write-contract
    description: Set to true to write the generated .concurrency.webnf directly into the target workspace root (default false keeps the workspace read-only and embeds the contract in concurrency_analysis.md)
    required: false
    default: "false"
---

# Concurrency Recommendations Skill: High-Performance Architectural Advisor

Use this skill to audit Go code across the sovereign fleet for concurrency correctness, lock contention, cacheline false-sharing, blocking I/O under locks, and syscall oversubscription. All recommendations MUST conform to **`AGENTS.md` Hard Invariants**:
- **Rule #9 (Nautilus Optimization Principle):** Write clean, flat, linear-indexed Go; **NEVER** add manual `_ [64]byte` struct padding hacks or platform-specific SIMD assembly.
- **Rule #14 (Zero Pointer-Chasing & Flat-SoA / RCU):** Eliminate `RWMutex`-guarded pointer maps on hot paths in favor of dense-ID flat-SoA slabs and RCU `atomic.Pointer` snapshots; eliminate `fmt.Sprintf`/`fmt.Fprintf` inside locks or hot paths (`fastlog`/`fastconv` only).
- **Rule #16 (Mandatory Nautilus Silicon Profiling):** Never recommend or ship speculative parallelism blind — distinguish CPU-bound work from kernel-contended I/O and gate every concurrency refactor with `nautilus.exe -profile-report` and `-profile-compare`.
- **Rule #17 (Zero Hardcoded Chip Assumptions):** Never hardcode fixed worker counts or chip-specific cache/ISA assumptions; query `hostos.NumCPU()` / adaptive pool sizing and let Nautilus Border 3 + `-mem=adaptive` govern alignment.

---

## Usage Patterns

- `/recommendConcurrency vkey-git`
- `/recommendConcurrency --targets "usegrammar, latentlingua" --interactive true`
- `/recommendConcurrency --targets sacp --files "sacp_session.go, sacp_mux.go" --write-contract true`

---

## Sovereign Concurrency Invariant Rules

| Invariant Rule | Name | Check & Violation Threshold | Remediation |
|---|---|---|---|
| **Rule V10** | **Lock-Order Graph (LOG) Cycles** | Nested mutex acquisitions ($A \to B \to A$) or undocumented $D_{\text{lock}} \ge 2$ hierarchies that risk deadlock. | Enforce flat lock hierarchy ($D_{\text{lock}} = 1$), atomic state machine, or strict documented monotonic order. |
| **Rule V12** | **Unbounded Select / Channel Blocking** | Channel `select` blocks without `default:`, `case <-ctx.Done():`, or `case <-time.After():`, **OR** bare blocking semaphore sends/receives (`sem <- struct{}{}`) outside a cancellable `select`. | Guard every `select` and semaphore acquire with `ctx.Done()`, timeout, or drop-safe `default:`. |
| **Rule V14** | **Cacheline False Sharing** | (a) Hot `atomic.Uint64` counters sharing a 64B line with a `sync.RWMutex` (turning read-only `RLock` hits into exclusive write bounces); (b) contiguous hot atomics/mutexes; (c) sharded arrays (`[N]shard`) whose struct size straddles 64B boundaries. | Group natural 64-byte per-stripe telemetry/state structs (e.g., 8 × `uint64` meaningful fields) or flat-SoA striped columns under `-mem=adaptive`. **NEVER** add manual `_ [64]byte` pads (`AGENTS.md` Rule #9). |
| **Rule V16** | **Locks Over Blocking I/O** | Holding any `sync.Mutex` / `sync.RWMutex` (especially process-global locks!) across `BindFileAddressSpace`, `BindNamed`, `WriteFileSLS`, `AppendFileSLS`, `Stat`/`ReadDir`, network sockets, or subprocess calls. | Snapshot data under lock and release before I/O, or serialize per-resource file appends outside `RWMutex` via a 1-buffered **`writeTok chan struct{}`** (never a process-global mutex across unrelated repos/files). |
| **Rule V18** | **Hot-Path Allocations & Contention** | Heap allocations ($> 0\text{ B/op}$), `fmt.Fprintf`/`fmt.Sprintf`, or mutex-serialized result aggregation inside concurrency loops or hot lookup paths. | Use slot-indexed flat slices (lock-free Fan-In), `scratchscope` / `sync.Pool` / contiguous byte arenas (`0 B/op`), `fastconv`, and RCU `atomic.Pointer` snapshots. |
| **Rule V20** | **Syscall-Storm / I/O Oversubscription** | Parallelizing fine-grained OS metadata syscalls (`hostos.Lstat`/`Stat`/`Open`) across many workers (`ParallelFor`), causing OS kernel/NTFS directory-lock contention and memory-commit bloat. | Batch at the OS/PAL layer first (e.g., single-pass `O(dirs)` `hostos.ReadDir` carrying native `ModTimeNano`/`Mode`, or file-backed `addressspace`), reserve `ParallelFor` for CPU-bound compute (hashing, compression, AST/delta), and prove every fan-out with `nautilus.exe -profile-compare`. |

---

## Primitive Selection & Architecture Matrix

Map every audited site to concrete sovereign `00ulib/substrate/concurrency` and Plinth primitives:

| Workload Pattern | Plane | Access Characteristics | Recommended Sovereign Primitive |
| :--- | :---: | :--- | :--- |
| **CPU-Bound Parallel Batch** | Data | Hashing, compression, pack deltas, AST/Merkle compute over $N$ independent items | **`concurrency.ParallelFor`** + pre-sized flat outcome slice `[]T` indexed by slot `i` (lock-free Fan-In, zero `waveMu`) |
| **Fine-Grained OS Metadata Walk** | Data | Scanning many files/dirs (`Stat`, `Lstat`, `ReadDir`) | **Single-pass `O(dirs)` `hostos.ReadDir`** (native `ModTimeNano`/`Mode`) — avoid multi-thread `Lstat` storms (Rule V20) |
| **Worker-Local Scratch Accumulation** | Data | Per-worker AST, encoding, or compression buffers | **`scratchscope`** / **`sync.Pool`** / flat-SoA arena (`-mem=adaptive`, $0\text{ B/op}$ steady state) |
| **Read-Heavy Global/Repo Lookup** | Control | $>99\%$ reads (compat maps, commit-graph cache, witness/policy tables) | **RCU Atomic Snapshot** (`atomic.Pointer[Snapshot]` over immutable flat-SoA table, 0 ns lock-free reads) |
| **Durable Per-Resource File Append** | Control/Data | Sequential WAL/slab/extent append without blocking readers | **Per-instance 1-buffered `writeTok chan struct{}`** outside `RWMutex` (proven in `refs/adph_refdb.go`) |
| **Per-Entity Serialized Work + Read Coalescing** | Control | Multi-caller repo/workspace operations | **`workpool.PartitionedPool`** (SingleFlight read coalescing + strict sequential mutator lanes) |
| **One-Shot Gate / Lazy Init / Breaker** | Control | Initialized once, checked continuously | **`atomic.Bool` / `atomic.Uint32` / `sync.Once`** (double-checked lock-free fast path) |
| **Fine-Grained Per-Key Serialization** | Control | Independent ref CAS or resource locks | **Sharded Flat-SoA Table** (`[16]shard` with natural 64B alignment) or **`PerResourceMutex`** (`D_lock = 1`) |
| **Bounded Concurrent Admission** | Control | Daemon connections, hook waves, remote pacer slots | **Buffered Semaphore `chan struct{}`** with `select` + `ctx.Done()` or non-blocking `default:` |

---

## Execution Protocol for the Agent

When this skill is triggered, execute the following **5-phase read-only audit** (never modify workspace source files unless the user explicitly asks to apply remediations; only write `.concurrency.webnf` to disk when `--write-contract true` is explicitly passed):

### 1. Code Scan & Discovery (Sovereign Tools Only)
* Scan target workspaces/files strictly using sovereign inspection tools (`vkey.exe inspect findgo`, `vkey.exe inspect bash grep`) — **never** built-in `grep_search` or `find_by_name`.
* **Regex Hygiene:** `vkey.exe inspect bash grep` uses `sovnfa`; avoid unescaped `(` or `\|` — run separate literal queries chained with `;` in one parallel batch.
* **Separate Production vs. Test Sites:** Filter `_test.go` mock/loopback mutexes out of the core findings matrix so every finding reflects live production paths.
* Identify all production instances of:
  * Locks & Pools: `sync.Mutex`, `sync.RWMutex`, `sync.Pool`, `sync.Once`, unused lock fields, and process-global mutexes guarding per-instance I/O.
  * Atomics & RCU: `sync/atomic` (`atomic.Uint64`, `atomic.Int32`, `atomic.Bool`, `atomic.Pointer`).
  * Channels & Blocking Ops: `chan `, `select {`, bare `<-` / `sem <-` acquires outside `select`.
  * Parallelism: `go func`, `concurrency.ParallelFor`, `concurrency.WaitBarrier`, `workpool.PartitionedPool`.

### 2. Deep Invariant Auditing (V10, V12, V14, V16, V18, V20)
* **V10:** Trace every nested lock acquisition ($D_{\text{lock}} \ge 2$) and verify absence of cycles.
* **V12:** Verify cancellation/timeout/`default:` guards on every `select` block AND every blocking semaphore send/receive.
* **V14:** Inspect struct field order for hot atomics adjacent to `sync.RWMutex`/`sync.Mutex` and non-64B-aligned shard arrays (recommend natural 64B striping, **never** `_ [64]byte` pads).
* **V16:** Inspect every `Lock()`/`RLock()` critical section for file/network/subprocess I/O (`BindFileAddressSpace`, `BindNamed`, `WriteFileSLS`, `AppendFileSLS`, `hostos.*`, `fmt.Fprintf`).
* **V18:** Identify per-call heap allocations (`oid.Hex()`, string concat, `fmt.Fprintf`) and mutex-serialized collection loops inside concurrent sections.
* **V20:** Flag any `ParallelFor` / worker fan-out wrapping OS metadata syscalls (`Lstat`, `Stat`, small file opens) and require Rule #16 silicon-profile proof (`-profile-report` / `-profile-compare`) before keeping or adding worker parallelism.

### 3. Priority-Ordered Triage & Reference Recognition
Classify every finding into four clear tiers:
* **P0 (Critical):** Rule V10 deadlock risks, Rule V12 unbounded hangs, Rule V16 exclusive locks held across heavy disk/network I/O on shared caches or slabs.
* **P1 (High):** Process-global locks serializing per-repo I/O, Rule V14 hot atomic/mutex false sharing, >99%-read `RWMutex` tables eligible for 0 ns RCU `atomic.Pointer`, Rule V20 syscall-storm regressions.
* **P2 (Medium):** Cross-shard 64B straddling, `waveMu` → lock-free slot-indexed Fan-In, minor bare semaphore sends.
* **P3 (Cleanup):** Unused mutex fields, redundant `sync.Once` / test-only hygiene.

Also explicitly list **Certified Compliant Reference Patterns** already in the workspace (e.g., existing RCU snapshots, `writeTok` channels, out-of-lock `BindFileAddressSpace`) so future edits preserve them.

### 4. Deliverable: Markdown Concurrency Audit Report (`concurrency_analysis.md`)
Write a structured report to the conversation artifact directory (`concurrency_analysis.md`, `UserFacing: true`) containing:
* **Executive Summary & Invariant Compliance Table** (V10, V12, V14, V16, V18, V20 status with exact clickable `file:///` line citations).
* **Priority-Ordered Findings Matrix** (Priority, File:Line, Current Primitive, Plane, Workload, Rule/Finding, Recommended Sovereign Primitive).
* **Certified Compliant Reference Patterns** already present in the workspace.
* **Concrete Refactoring Blueprint** (drop-in Go diffs obeying Rules #9, #14, #16, #17 — zero manual pads, zero `fmt`, zero locks over I/O).
* **Silicon Profiling Verification Plan** (exact `PLINTH_PROFILE_HZ=2000` + `nautilus.exe -profile-compare` commands to gate the P0/P1 changes when applied).

### 5. Deliverable: Declarative `.concurrency.webnf` Contract
Always include the formal `.concurrency.webnf` specification in `concurrency_analysis.md` (and write it to `<workspace>/.concurrency.webnf` **only** when `--write-contract true` is requested):

```webnf
; ==========================================================================
; SOVEREIGN CONCURRENCY DECLARATION CONTRACT (weBNF)
; ==========================================================================

CONTRACT_ID          = "CONTRACT-CONCURRENCY-AUTODETECT-001" ;
WORKSPACE_TARGET     = "<silo>/<workspace>" ;
APPLY_CONCURRENCY    = "ENABLED" ;

; MEMORY & CACHELINE POLICIES (AGENTS.md Hard Invariants #9, #14, #16, #17):
ISOLATION_PADDING    = "NATURAL_VCPU_STRIPING_NO_MANUAL_PADS" ;
PROHIBIT_MANUAL_PADS = true ;
DATA_PLANE_STREAM    = "FLAT_SOA_LOCK_FREE_OR_RCU_SNAPSHOT" ;
CONTROL_PLANE_CHAN   = "BUFFERED_SELECT_WITH_GUARD" ;
IO_SERIALIZATION     = "PER_RESOURCE_WRITE_TOKEN_OUTSIDE_MUTEX" ;
PROFILE_GATED_FANOUT = true ;

; INVARIANT VERIFICATION (Rules V10, V12, V14, V16, V18, V20):
MAX_LOCK_DEPTH       = 1 ;
ALLOW_LOCKS_OVER_IO  = false ;
SELECT_TIMEOUT_GUARD = true ;
HOT_PATH_ALLOC_BYTES = 0 ;
ALLOW_SYSCALL_STORM  = false ;
STATUS               = "AUDITED_READY_FOR_REMEDIATION" ;
```
