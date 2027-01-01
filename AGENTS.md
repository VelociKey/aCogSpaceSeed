# Sovereign Agent Registry & Fleet Governance

> [!IMPORTANT]
> **Authoritative Platform Governance for AI Agents (Gemini & Claude)**  
> This specification defines the absolute mathematical boundaries and operational rails for the VelociKey sovereign software fleet.

---

<hard_invariants>
## Top 10 Zero-Tolerance Hard Invariants

1. **NO RAW GIT:** Never execute raw `git init`, `git add`, `git commit`, or `git push` directly inside silo workspaces. Always use sovereign `vkey construct preserve/add/status/both` toolchain helpers.
2. **NO POWERSHELL & NO SERIAL BATCH-EDITING LOOPS:** Never write or execute PowerShell (`pwsh`) or `.ps1` scripts. For single-file surgical logic edits, use built-in IDE tools (`view_file`, `write_to_file`, `replace_file_content`). For repetitive pattern migrations or multi-file transforms (>= 3 sites), agents are STRICTLY PROHIBITED from running serial `replace_file_content` loops. Always use Go-native batch polyfills (`vkey inspect bash sed`, `vkey inspect scan-replace`) to execute whole-workspace updates in a single round-trip.
3. **NO ROOT README.md:** Never create `README.md` at workspace roots. All documentation must reside strictly in taxonomy directories under `000ALL/cognition/`.
4. **PURE NATIVE GO & NO CGO:** Avoid CGo (C-bindings) and npm/Node.js packages. Use pure Go to eliminate context-switching latency (~80ns) and maintain cross-platform portability.
5. **PREFIX-FREE TAXONOMY & ROLE ENTRY POINTS:** Workspace names must be strictly prefix-free (e.g. `nautilus`, `ingress`, `commerce`). Active source code lives under `81000-active-source/` using role-based entry point names (`<role_name>.go`), explicitly deprecating generic `main.go`.
6. **DECLARATIVE FLUTTER & NO RAW CSS/HTML:** Never edit raw `.css` or `.html` files directly in `web_release/` or deployment directories. All UI must be authored strictly as declarative Dart ($\text{UI} = f(\text{State})$) in `81000-active-source/ui/` and bound to the Go Hub via `dart:js_interop` / SACP (see @.agents/rules/flutter_gohub.md).
7. **SOVEREIGN AGENT SANDBOXING (com.velocikey.vkeygit):** When performing multi-file refactoring, experimental optimizations, or risky AST mutations, agents MUST autonomously spin up an isolated scratch sandbox under `~/.velocikey/sandboxes/` (`%USERPROFILE%\.velocikey\sandboxes\`; `00flow/hydrationcache/c0990-ephemeral-scratch/sandboxes/` was the legacy pre-v2 path) (unquoted executable path; never ask the user to type `/vkeygit` slash commands in chat): **Scenario A** (single repo or workspaces inside 1 family repo) via `C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox create -dir <workspace_or_repo> -name <name> -scope <rel1,rel2> -q`; **Scenario B** (coordinated refactor across 2+ separate Git repos with shared API/type edits) via `vkeygit.exe sandbox create -name <name> -workspaces <ws1,ws2,...> -q` (or repeatable `-anchor <dir>[:<scope>][@<mount>]` or `-manifest <file.slice.webnf>`); **Scenario C** (independent parallel agent tasks) via separate sandboxes per worker verified with `sandbox check-conflicts <sb1> <sb2>`. Build and test inside sandboxes strictly via `C:\aCogSpaceSeed\00flow\forge\96000-internal-executables\realize.exe -sandbox <sandbox_path> -workspace <ws1,ws2> -test` (auto-forces `-stage-only` and isolated `.skim-sandbox/cache/`; never run raw `go test` or promote to Forge from a sandbox). Save milestones via `sandbox checkpoint -dir <sandbox_path> -m "..." -q` (undoable via `sandbox rollback`), merge verified changes via default 100% lock-free OCC review branch (`sandbox merge -dir <sandbox_path>`) or narrow-fenced atomic 2PC `--direct-merge` (recovering any interrupted 2PC journal via `--resume` or `--abort-tx`), and tear down via `sandbox discard -dir <sandbox_path> -q` (see @.agents/rules/vkeygit_sandbox.md).
8. **NO BUILT-IN SEARCH, NO BINARY ARTIFACT INSPECTION, & ZERO-TRAVERSAL ON ROOT/BINARIES:** Main agents and autonomous subagents are STRICTLY PROHIBITED from calling built-in IDE search tools (`find_by_name`, `grep_search`). Furthermore, broad un-scoped searches across the workspace root (`c:\aCogSpaceSeed`, `.`), `.git/`, `hydrationcache/`, `c0990-ephemeral-scratch/`, or Forge binary directories are forbidden (while targeted inspection and editing strictly inside the agent's own active sandbox working tree `~/.velocikey/sandboxes/<name>/...` — formerly `00flow/hydrationcache/c0990-ephemeral-scratch/sandboxes/<name>/...` in legacy pre-v2 — excluding `.vkeysandbox/`, `.skim-sandbox/cache/`, `.reaping/`, and `.git/` is permitted), and produced binary artifacts (`*.b1.mir`, `*.exe`, `*.qdag.bin`, `*.wvm1`, `*.wir1`, `*.sls`) MUST NEVER be opened or examined via `read_file`, `view_file`, or `vkey inspect bash cat/head/tail/grep`. All codebase navigation and code search must strictly use sovereign `00flow/fab-aides` inspection tools (`vkey inspect findgo`, `vkey inspect bash grep`, `vkey inspect bash find`).
9. **THE NAUTILUS COMPILER OPTIMIZATION PRINCIPLE:** In all generated Go code, agents are strictly forbidden from implementing manual platform-specific SIMD assembly, unrolled intrinsics, or artificial struct padding hacks (`_ [64]byte` pads). Write clean, idiomatic Go data structures and linear memory indexing over raw Plinth memory slices (`as.Bytes()`). The Nautilus Sovereign Three-Border Compiler (`nautilus.exe`) automatically detects host chip architecture (Zen 4 AVX-512, Intel AVX2, ARM NEON) and emits optimal vectorization (see @.agents/rules/compiler_nautilus.md).
10. **NON-INTERACTIVE CLI INVARIANT:** AI agents and subagents must append non-interactive flags (`-q`, `--force`, `-y`) to all executed commands and CLI binaries to prevent hanging in interactive confirmation loops.
11. **ZERO HARDCODED EMPIRICAL CONSTANTS (SELF-CALIBRATING SOLVERS):** Never use hardcoded empirical, statistical, or tuning constants (magic numbers) in physical, numerical, or statistical solvers. Strictly separate universal physical/mathematical constants (e.g., standard gravity $g$, seawater density $\rho_0$, standard atmosphere $P_0$, exact spectral/astronomical identities) from empirical or regime-dependent parameters (e.g., heteroscedastic inverse-variance weights, Tikhonov/ridge regularization penalties, Kalman/kinematic filter gains, ensemble perturbation scales, and climatological reference baselines). All empirical and regime-dependent parameters must be self-calibrated dynamically from causal pre-cutoff ($t \le t_0$) observations or derived from closed-form physical equations, and verified by unit tests asserting parameter non-degeneracy across distinct stations or datasets (see @.agents/rules/self_calibrating_solvers.md).
12. **ZERO `stdcompat` & MANDATORY `00ulib` DIRECT BINDING:** Never import legacy Go stdlib packages (`os`, `crypto/*`, `net`, `net/http`, `net/url`, `compress/*`, `archive/*`, `encoding/{hex,base64,pem,asn1}`, `regexp`, `log/slog`, `math/big`) in non-test sovereign fleet source code (`00flow/*`, `00ulib/*`, `00skim/*`) whenever an authoritative `00ulib` library exists. Tier-2 applications (`00skim/*`, `00flow/fab-aides`, and downstream fleet applications) MUST call `00ulib` libraries exclusively and MUST NOT bypass `00ulib` to call `plinth/osdoor`, `plinth/*`, or `plinth-pal` directly; `00ulib` libraries are the sole callers of Single-Door `plinth/osdoor`. Never rely on silent Border 1 `00ulib/substrate/stdcompat` fallback or write optimization/workaround shims inside `stdcompat` for production binaries (see @.agents/rules/sovereign_00ulib_mandate.md).
13. **GRAMMAR-CONTROLLED BORDER 1 & LEGACY `go_pure_*` / `pureGoParserBody` FREEZE:** Border 1 syntax parsing and projection MUST be driven strictly by `.webnf` grammar specifications compiled via `grammar-ur` -> `grammar-use`, with language-agnostic lowering in `SyntaxFlatAST` / `CompLangFlatAST` / Border 2 / Border 3. Agents are STRICTLY PROHIBITED from adding new non-test `go_*.go` files in `nautilus/81000-active-source/border1/`, growing the LOC of frozen legacy `border1/go_pure_*.go` or `border1/go_common_*.go` files (enforced mechanically by `TestBorder1LegacyGoPureFreezeRatchet`), adding operator desugaring workarounds (e.g., `abs`) in Border 1 instead of native Border 3 UAC lowering, or adding lines/templates to `grammar-ur/81000-active-source/parsergen/pure_emitter.go`'s frozen `pureGoParserBody` (enforced by `TestParsergenPureGoTemplateFreezeRatchet`).
14. **ZERO POINTER-CHASING, ZERO `fmt.Sprintf`, & BORDER-3-VECTORIZABLE FLAT-SoA CODEGEN:** In all generated and modified non-test Go code: (a) **NEVER design pointer-chasing graphs, linked lists, recursive tree walkers, or `RWMutex`-guarded pointer maps on hot paths** — use dense-ID flat-SoA value slabs, contiguous slices, iterative loops, and RCU atomic snapshots (`-mem=adaptive`); (b) **NEVER use `fmt.Sprintf`, `fmt.Printf`, `fmt.Println`, `strconv`, or `log/slog`** — use `00ulib/substrate/fastlog` for logging, `00ulib/substrate/fastconv` (or zero-alloc stack byte buffers in zero-dep Plinth bedrock) for formatting, and typed sentinel errors; and (c) **write clean, naturally aligned, flat linear-index loops so Nautilus Border 3 performs automatic vectorization**, rather than hand-coding SIMD intrinsics, manual unrolling, or `_ [64]byte` struct pads inside Go source code (see @.agents/rules/compiler_nautilus.md and @.agents/rules/sovereign_00ulib_mandate.md).
15. **ADVERSARIAL-BY-DEFAULT PLINTH SECURITY & PAL-ONLY OS ISOLATION:** (a) Never implement "happy path" or fail-open security defaults (no unpinned `InsecureSkipVerify` pass-throughs, no predictable timestamp/PID RNG fallbacks, no cleartext downgrades) — security enforcement (SSRF/IMDS, DNS quorum/Bailiwick, TLS 1.3 + X.509 + FIPS 203 PQ KEM, disallowed root filtering) MUST live inside `plinth-core/nal` behind Single-Door `plinth-core/osdoor`; (b) `00flow/plinth/pal` is the SOLE location permitted to contain OS-specific `//go:build` files, raw OS syscalls, or `runtime.GOOS` platform branching; and (c) `plinth-core/sal` unifies both local storage (`pal/{fs,vm}`) and networked storage (`plinth-core/nal` -> `pal/net`) behind a thin `osdoor` (see @.agents/rules/adversarial_plinth_security.md).
16. **MANDATORY NAUTILUS SILICON PROFILING & DIFFERENTIAL ANALYSIS:** Every application development, optimization, and compiler checkpoint MUST use Nautilus's zero-DWARF silicon profiler to measure before changing and verify after changing — never optimize blind. `-emit-prov` is **enabled by default** in Nautilus and `realize.exe` (`<bin>.prov.sls` + `.perf.map` zero-DWARF sidecars emitted automatically; pass `-emit-prov=false` only to opt out). All Tier-2 applications (`00skim/*`, `00flow/fab-aides`, and downstream fleet binaries) MUST wire `00ulib/substrate/hostos.StartSiliconProfileFromEnv()` (`PLINTH_PROFILE_HZ=2000`, `PLINTH_PROFILE_OUT=<out.prof.sls>`); compiler checkpoints MUST additionally capture `nautilus.exe` self-profiles (`-profile-out <out.prof.sls> -profile-sample-hz 2000 -profile-alloc-sites -profile-borders`). Analyze every run via `nautilus.exe -profile-report` (Top-20 CPU/line hotspots, I-cache footprint, alloc-sites, and `ScratchArena` telemetry), gate every optimization with `-profile-compare` (or `-profile-compare-arch` across chips) against baseline `.prof.sls` + `.prov.sls`, and use `-prov-compare <base.prov.sls>,<cand.prov.sls>` for standalone static `.text` / package code-size regression checks without requiring a runtime profile (see @.agents/rules/compiler_nautilus.md).
17. **ZERO HARDCODED CHIP-ARCHITECTURE ASSUMPTIONS (`grammar-chip`-DRIVEN ONLY):** Neither compiler lowering code nor library/application code may assume a specific chip architecture or hardcode chip-dependent decisions. Strictly prohibited in non-test Go code: (a) branching on chip/ISA names (`TargetArch == ...`, `IsX86`, `amd64`, `arm64`, etc.); (b) hardcoding host/little-endian serialization (`binary.LittleEndian`) for target `.rdata` or instruction emission instead of reading `tbl.IsBig` from `grammar-chip`; (c) embedding ISA encoding bitmasks or immediate constants (e.g., RVV `vtype` masks) in Go lowering instead of declarative `.webnf` rules in `00flow/unilangunichip/grammar-chip`; and (d) hardcoding fixed register-count budgets (e.g., assuming 16 XMM/YMM regs) instead of querying `CompiledRuleTable` (`len(tbl.VecRegs)`, `HasOp`, capabilities, vector widths, pipe counts, and latencies) directly from `grammar-chip` (see @.agents/rules/compiler_nautilus.md).
18. **FIX PRE-EXISTING ISSUES IMMEDIATELY (ZERO-POSTPONEMENT):** Never dismiss a discovered build error, failing test, blast-radius stratum failure, static audit violation, or repository/index defect as "unrelated / pre-existing" or postpone it to a nebulous future follow-up. Diagnose and fix it immediately under sovereign rails (`vkeygit.exe sandbox`, `realize.exe -test`, `vkey.exe construct preserve`) so the full affected build/test blast radius is 100% green before reporting completion — pausing only when the failing workspace is under an explicit user ZERO-TOUCH freeze or requires credentials/destructive approval (see @.agents/rules/fix_preexisting_issues.md).
</hard_invariants>

---

<prohibited_executables>
## Prohibited Executables & Tool Governance Policy

- **NO PYTHON / SCRIPT INTERPRETERS:** Agents must NEVER run `python`, `python3`, or `.py` scripts autonomously (rare override: `SOVEREIGN_ALLOW_PYTHON=1` or `vkey inspect exec-python`).
- **NO DIRECT GO / RAW TOOLCHAINS:** Agents must NEVER run raw `go build`, `go test`, or `go run` outside of sovereign `realize.exe`.
- **NO BUILT-IN FD/RIPGREP TOOLS:** Built-in `find_by_name` and `grep_search` are prohibited by workspace governance; use sovereign `vkey inspect` tools instead.
</prohibited_executables>

---

<tool_decision_matrix>
## Sovereign Tool Action Decision Matrix

| Action Required | Sovereign Command / Tool |
| :--- | :--- |
| **Build / Test Workspace** | `C:\aCogSpaceSeed\00flow\forge\96000-internal-executables\realize.exe -workspace <name>` |
| **Speculative Sandbox (Single / Multi-Repo)** | `C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox <create\|status\|diff\|checkpoint\|rollback\|merge\|check-conflicts\|discard>` |
| **Build / Test Inside Sandbox** | `C:\aCogSpaceSeed\00flow\forge\96000-internal-executables\realize.exe -sandbox <sandbox_path> -workspace <ws1,ws2> -test` |
| **Silicon Profile & Differential Report** | `nautilus.exe -profile-out <p.prof.sls> -profile-sample-hz 2000 -profile-alloc-sites` (`-emit-prov` default-on) then `-profile-report` / `-profile-compare` / `-prov-compare <base.prov.sls>,<cand.prov.sls>` |
| **Locate Go Files / Types in $O(1)$** | `C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkey.exe inspect findgo -query <name>` |
| **Search Code Across Workspaces** | `C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkey.exe inspect bash grep -r <pattern> <dir>` |
| **Multi-File Batch Refactor** | `C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkey.exe inspect bash sed -i "s/old/new/g" <files>` |
| **Codebase Conformance / Linter Audit** | `C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkey.exe inspect slog-check / audit-imports` |
| **Cross-Platform Shell Operations** | `C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkey.exe inspect bash <ls\|cat\|grep\|find\|sed\|head\|tail\|cp\|mv\|rm\|mkdir>` |
| **Git / Versioning Operations** | `C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkey.exe construct <preserve\|add\|status\|both>` |
| **Formal Prover & Verification** | `C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkey.exe prove` |
</tool_decision_matrix>

---

<brain_and_memory_governance>
## The 3-Tier Sovereign Brain & Hydrationcache Architecture

1. **Tier 1: Runtime Session Brain (`%USERPROFILE%\.gemini\antigravity\brain\<id>\`):**
   - Machine-local session storage containing transcripts (`transcript.jsonl`), background task logs, and user-facing artifacts.
   - All internal temporary scratch scripts and data MUST be routed to `<appDataDir>\brain\<id>\scratch\` with `UserFacing: false`.
   - Indexed in Antigravity v2.21.1 for ⌘+K (Ctrl+K) full-text conversation search.
2. **Tier 2: Quantum-Safe Cognitive DAG Memory (`vkeygit memory`):**
   - Checkpointed AST diffs, task snapshots, and benchmark scorecards cryptosealed into content-addressed memory under `~/.velocikey/sandboxes/` (`%USERPROFILE%\.velocikey\sandboxes\`; legacy pre-v2 path was `00flow/hydrationcache/c0990-ephemeral-scratch/sandboxes/`).
3. **Tier 3: Institutional Fleet Cognition (`000ALL/cognition/`):**
   - Permanent monorepo repository of blueprints, mathematical contributions, compendiums (`c0411-compendium`), and sovereign narratives committed to Git `zenith` branches.
4. **Disposable Hydrationcache Principle:**
   - `00flow/hydrationcache/c0990-ephemeral-scratch/` is a **purely disposable acceleration cache**.
   - If purged, the fleet suffers **ZERO functional impact**; all source code and attestation integrity remain intact.
</brain_and_memory_governance>

---

<agent_roles>
## Sovereign Agent Roles & Core Protocols

- **Conductor:** Orchestrator of multi-step workflows. Definitions and state reside in `/conductor`.
- **Antigravity (IDE Agent):** Resident pair-programming assistant within Antigravity IDE. For multi-site edits, dispatches Go-native batch polyfills (`vkey inspect bash sed`) rather than serial loops.
- **Jules (Engineering Agent):** Autonomous software engineer operating in the cognitive layer. Employs the **Jules Repoless Loop** with a strict **3-attempt autonomous healing limit**.
- **NATVS Engine:** Fleet-aware lifecycle engine governing Negotiation, Assimilation, Transformation, Verification, and Synthesis.
</agent_roles>

---

<domain_rules_index>
## Modular Domain Rules Index

For specialized domain contracts, consult the authoritative rules:
- **Nautilus Compiler Optimization & Borders:** @.agents/rules/compiler_nautilus.md
- **Family Governance & 12-Step Promotion:** @.agents/rules/family_governance.md
- **Declarative Flutter & Go Hub SACP:** @.agents/rules/flutter_gohub.md
- **Concurrency & Plinth Substrate Arenas:** @.agents/rules/concurrency_plinth.md
- **Ephemeral Scratch Sandboxing & Memory:** @.agents/rules/vkeygit_sandbox.md
- **Self-Calibrating Solvers & Zero Magic Numbers:** @.agents/rules/self_calibrating_solvers.md
- **Sovereign `00ulib` Mandate & Zero-`stdcompat` Policy:** @.agents/rules/sovereign_00ulib_mandate.md
- **Adversarial Plinth Security & PAL-Only OS Isolation:** @.agents/rules/adversarial_plinth_security.md
- **Fix Pre-Existing Issues Immediately:** @.agents/rules/fix_preexisting_issues.md
- **VelociKey Redoubt Defensive Falsification & Containment:** @.agents/rules/redoubt_guardrails.md
</domain_rules_index>