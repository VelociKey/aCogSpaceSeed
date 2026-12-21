# Sovereign Rule: Nautilus Three-Border Compiler & Optimization Principles

> **Scope:** Applicable to all compiler, toolchain, and low-level code generation tasks across the sovereign fleet.  
> **Governed Workspaces:** `00flow/nautilus`, `00flow/chipgrammar`, `00flow/macroir`, `00flow/adph`.  
> **Fast Epistemic Orientation Guide:** @c:\aCogSpaceSeed\00flow\unilangunichip\unilangunichip-info\00100-specification\EPISTEMIC_BORDER_STRATIFICATION.md

---

<hard_invariants>
## 1. The Nautilus Compiler Optimization Principle (Zero Hand-Rolled SIMD or Padding Hacks)
1. **NO MANUAL PLATFORM SIMD OR INTRINSICS:** In all generated Go code, agents are strictly forbidden from writing hand-rolled platform-specific SIMD assembly, unrolled intrinsics, or architecture-specific vector intrinsics.
2. **NO ARTIFICIAL STRUCT PADDING HACKS:** Hand-rolled `_ [64]byte` padding fields are strictly prohibited. They bloat struct sizes, induce cacheline fragmentation, and distort compiler layout analysis.
3. **LINEAR MEMORY INDEXING OVER PLINTH:** Code must be written with clean, natural, idiomatic Go data structures and linear memory indexing over raw Plinth memory slices (`as.Bytes()`).
4. **COMPILER-DRIVEN OPTIMIZATION:** The Nautilus Sovereign Three-Border Compiler (`nautilus.exe`) automatically detects the host workstation chip architecture (Zen 4 AVX-512, Intel AVX2, ARM NEON), optimizes struct layout and cacheline alignment, analyzes loop dependencies, fuses micro-architectural registers, and emits optimal vectorization.
5. **NEVER INSPECT PRODUCED BINARY ARTIFACTS:** Compiled `*.b1.mir` files (`WB1M`), like `*.exe` files and `*.qdag.bin` files, are produced binary build outputs and must NEVER be examined with `read_file`, `view_file`, or text inspection utilities (`cat`, `head`, `tail`, `grep`).
6. **GRAMMAR-CONTROLLED BORDER 1 & FREEZE RATCHET:** Never add Go-specific lowering hacks or grow legacy `border1/go_pure_*.go` / `go_common_*.go` files, and never expand `grammar-ur/parsergen/pure_emitter.go`'s hardcoded `pureGoParserBody` template. Enforced by `TestBorder1LegacyGoPureFreezeRatchet` and `TestParsergenPureGoTemplateFreezeRatchet`. All syntax changes belong in `.webnf` + language-agnostic `grammar-ur` codegen; operator lowering (`SubOpAbs`, etc.) belongs in language-agnostic Border 2/Border 3.
7. **ZERO POINTER-CHASING, ZERO `fmt.Sprintf`, & BORDER-3-VECTORIZABLE FLAT-SoA CODEGEN:** In all generated and modified non-test Go code: (a) **NEVER use pointer-chasing graphs, linked lists, recursive walkers, or `RWMutex` pointer maps on hot paths** — use dense-ID flat-SoA value slabs, contiguous slices, iterative loops, and RCU atomic snapshots (`-mem=adaptive`); (b) **NEVER use `fmt.Sprintf`, `fmt.Printf`, `fmt.Println`, `strconv`, or `log/slog`** — use `00ulib/substrate/fastlog` for logging, `00ulib/substrate/fastconv` (or stack byte buffers in zero-dep Plinth bedrock) for formatting, and typed sentinel errors; and (c) **code for Nautilus Border 3 automatic vectorization** via clean linear-index loops over flat-SoA data rather than manual SIMD, unrolling, or `_ [64]byte` pads in Go source.
8. **MANDATORY NAUTILUS SILICON PROFILING & DIFFERENTIAL ANALYSIS (ALL APPLICATIONS & COMPILER):** Never optimize by guesswork. Every application build/optimization cycle and every Nautilus compiler checkpoint MUST follow the 4-step silicon-guided loop: (a) **Zero-DWARF provenance (default-on)** — `-emit-prov` defaults to `true` in Nautilus and `realize.exe`, emitting `<bin>.prov.sls` + `.perf.map` sidecars automatically (pass `-emit-prov=false` or `SOVEREIGN_EMIT_PROV=0` only to opt out); (b) **Capture 2000 Hz silicon profiles** — for `nautilus.exe` itself via `-profile-out <path.prof.sls> -profile-sample-hz 2000 -profile-alloc-sites -profile-borders`, and for every Tier-2 application via `00ulib/substrate/hostos.StartSiliconProfileFromEnv()` (`PLINTH_PROFILE_HZ=2000`, `PLINTH_PROFILE_OUT=<path.prof.sls>`, plus `SyncScratchArenaTelemetry()`); (c) **Diagnose hotspots** via `nautilus.exe -profile-report <cand.prof.sls> -prov <bin.prov.sls>` (plus `-profile-func <substr>` for line-level breakdown and `-profile-folded` for call-graph flamegraphs) to inspect Top-20 CPU hotspots, caller graphs, slow-path alloc sites, I-cache pressure, and `ScratchArena` reclamation; and (d) **Gate changes differentially** via `nautilus.exe -profile-compare <base.prof.sls>,<cand.prof.sls> -prov-base <base.prov.sls> -prov-cand <cand.prov.sls>` (or `-profile-compare-arch` across silicon targets), plus standalone static `.text` / package diffing via `nautilus.exe -prov-compare <base.prov.sls>,<cand.prov.sls>` (no runtime `.prof.sls` required).
9. **ZERO HARDCODED CHIP-ARCHITECTURE ASSUMPTIONS OR DECISIONS (`grammar-chip` SINGLE SOURCE OF TRUTH):** Every chip-dependent compiler decision in Border 3 and `isa/` MUST be derived dynamically from the compiled `grammar-chip` `.webnf` descriptor (`CompiledRuleTable` / `TargetSilicon`) — NEVER hardcoded in Go. Specifically forbidden: (a) chip/ISA name string checks; (b) hardcoded `binary.LittleEndian` when emitting target `.rdata` descriptors or machine bytes (always dispatch via `tbl.IsBig`); (c) hardcoded ISA encoding bitmasks/immediates (e.g., RVV `vtype` values) in Go lowering rather than `.webnf` rules; and (d) hardcoded register-pool counts or unroll limits instead of reading `len(tbl.VecRegs)` / `len(tbl.GPRs)` / `TotalPipes` / `LatencyCycles` from `grammar-chip`. Enforced by Border 3 chip-agnostic purity ratchet tests.
</hard_invariants>

---

<border_architecture>
## 2. The Three-Border Pipeline Architecture & Epistemic Separation

```
Border 1 (Polyglot Frontend)    --> Macro-IR Serialization (WIR1)   [Language: KNOWN    | Chip: AGNOSTIC]
Border 2 (Nine-Field Optimizer) --> VM-IR Serialization (WVM1)      [Language: AGNOSTIC | Chip: AGNOSTIC]
Border 3 (Backend Scheduler)   --> Native Silicon Machine Code      [Language: AGNOSTIC | Chip: KNOWN]
```

1. **Border 1 — Language Known, Chip Agnostic (`border1/`):** Lowers 1,042+ source dialects into non-recursive, flat-block 128-bit `Instruction128` Macro-IR (`WIR1`). Strictly forbidden from importing chip target metadata (`grammar-chip`, `targets`, `chelm`).
2. **Border 2 — Language Agnostic, Chip Agnostic (`border2/`):** Applies 40 Archimedean Strength-Reduction Laws, Nine-Field Langlands E-Graph equality saturation (pointer-free `ENode`), Dead-WAW register elimination, and Sethi-Ullman / Ershov topological cut-width canonicalization over a zero-pointer `FlatDAG`. Strictly forbidden from importing `grammar-language`, `grammar-chip`, `targets`, or `chelm`.
3. **Border 3 — Language Agnostic, Chip Known (`border3/`):**
   - **Default Engine:** Deterministic Zero-Pointer `FlatDAG` Negative-Late PERT (`NL-PERT`) Instruction Scheduler (`-nlpert=off|peephole|reorder|full`, `-nlpert-cpu`) with **CDC 6000/7000 `FTN` Topological Register-Availability Pressure Control ($R_{\max}$)**, using target `chipgrammar` pipeline latencies, cross-die penalties, and hardware pipe counts (`target.TotalPipes`).
   - **Deterministic Ablation & Analytical Oracle:** Four-arm NL-PERT scheduling (`-nlpert=off|peephole|reorder|full`, `-nlpert-cpu`) replaces legacy genetic `CHELM` autotuning; `chelm` is strictly a read-only cycle-accurate emulator/oracle for attestation and diagnostics.
4. **Disaggregated State Preservation:** Intermediate states between borders are serialized via pure Go binary codecs (`wire.SerializeMacroIR` = `WIR1`, `wire.SerializeVMIR` = `WVM1`), enabling border-by-border execution and verification.
</border_architecture>

---

<toolchain_decision_matrix>
## 3. Compiler Execution & Verification Commands

| Compiler Task | Sovereign Command |
| :--- | :--- |
| Build Workspace via Nautilus | `C:\aCogSpaceSeed\00flow\forge\96000-internal-executables\realize.exe -workspace <name>` |
| Zero-DWARF Provenance (Default On) | Enabled by default (`-emit-prov=true`) — emits `<out>.prov.sls` + `.perf.map` sidecars; pass `-emit-prov=false` to disable |
| Self-Profile Nautilus Compile | `nautilus.exe -workspace <path> -profile-out <out.prof.sls> -profile-sample-hz 2000 -profile-alloc-sites -profile-borders` |
| Profile Any Fleet Application | `PLINTH_PROFILE_HZ=2000 PLINTH_PROFILE_OUT=<out.prof.sls> <app.exe> ...` (via `hostos.StartSiliconProfileFromEnv()`) |
| Inspect & Compare Profiles | `nautilus.exe -profile-report <cand.prof.sls> -prov <bin.prov.sls>` / `-profile-compare <base.prof>,<cand.prof> -prov-base <b.prov> -prov-cand <c.prov>` / `-prov-compare <base.prov.sls>,<cand.prov.sls>` |
| Staged Non-Stranding Build | `realize.exe -workspace <name> -stage-only` |
| Deterministic NL-PERT Scheduling | `nautilus.exe -workspace <path> -nlpert-cpu -nlpert=full` |
| Differential A/B Benchmark | `realize.exe -workspace <name> -ab` |
| Fixed-Point Self-Hosting | `nautilus2.exe -workspace 00flow/nautilus2` |
</toolchain_decision_matrix>
