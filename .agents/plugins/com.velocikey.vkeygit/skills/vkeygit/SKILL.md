---
name: com.velocikey.vkeygit
displayName: vkeygit
description: >-
  Sovereign ephemeral scratch sandboxing (skim-sandbox v2.0 mated engine), Scenario B unified multi-repo sandboxes with synthetic go.work overlays, journaled 2PC lock-free OCC merge-back, and quantum-safe cognitive DAG memory for Antigravity V2 LLM Agents (Gemini & Claude).
  Use to create single-repo or cross-repo scratch worktrees for speculative coding and isolated realize.exe testing, inspect wait-free bounded Myers diffs, save super-checkpoints, run parallel Cospan conflict pre-flights, merge back verified changes atomically, or maintain branching cognitive memory.
---

# vkeygit: Ephemeral Sandboxing & Cognitive Memory Guide

`vkeygit.exe` (Nautilus-mated from `00skim/skim/vkey-git` + `00skim/skim/skim-sandbox`, with identical `sandbox` subcommands available in `vkey.exe sandbox` and standalone `skim-sandbox.exe`) provides Antigravity V2 agents with **hardened single-repo and unified multi-repo ephemeral sandboxes** and **content-addressed cognitive DAG memory**.

---

## Autonomous CLI Execution Rules (CRITICAL FOR ALL AGENTS)

> [!IMPORTANT]
> **NEVER ask the user to type `/vkeygit` or `/vkeygit-sandbox-create` in the chat UI.**
> Those slash commands are user-facing triggers; **agents must always invoke `vkeygit.exe` directly** via `run_command` using `C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe` (or `C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkey.exe sandbox ...`).
>
> **3 Mandatory Invocation Rules on Windows (`pwsh`):**
> 1. **Do NOT quote the executable path:** Never run `"C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe" sandbox ...` (a quoted string at the start of a line without `&` causes `ParserError: Unexpected token 'sandbox'`). Always pass the unquoted path.
> 2. **Choose Scenario A (`-dir` + `-scope`) vs Scenario B (`-workspaces` | `-anchor` | `-manifest`):** Duplicate `-dir` flags, conflicting `-dir` + positional arguments, unknown `--flags`, and empty `-scope ""` / `-scope ","` fail closed (`exit 1`). Do not mix `-dir`/`-scope` with `-workspaces`, `-anchor`, or `-manifest`.
> 3. **Test inside sandboxes via `realize.exe -sandbox <sandbox_path>`:** Never run raw `go test` and never promote to Forge from a sandbox; `-sandbox` forces `-stage-only`, binds `<sandbox>/.skim-sandbox/overlay.go.work`, and isolates caches under `<sandbox>/.skim-sandbox/cache/`.

---

## Agent Operational Workflows

### Scenario A / B / C Selection Table

| Scenario | When Agent MUST Choose It | Creation Command | Build / Test | Merge Protocol |
| :--- | :--- | :--- | :--- | :--- |
| **Scenario A** *(Single Repo / 1 Family)* | Edits confined to 1 Git repo or multiple workspaces inside 1 family repo (e.g., `vkey-git` + `skim-sandbox` in `00skim/skim`) | `vkeygit.exe sandbox create -dir <repo_or_ws> -name <id> -scope <rel1,rel2> -q` | `realize.exe -sandbox <sb> -workspace <ws> -test` | Default lock-free OCC review branch (`sandbox merge -dir <sb>`) or narrow-fenced `--direct-merge` |
| **Scenario B** *(Unified Multi-Repo)* | Coordinated refactor crossing 2+ separate Git repos with shared API/type changes that must compile and test together (e.g., `plinth-core` + `hostos` + `skim-sandbox`) | `vkeygit.exe sandbox create -name <id> -workspaces plinth-core,hostos,skim-sandbox -q` *(or repeatable `-anchor <dir>[:<scope>][@<mount>]` or `-manifest <file>`)* | `realize.exe -sandbox <sb> -workspace plinth-core,hostos,skim-sandbox -test` *(forced `-stage-only`)* | Atomic/compensating 2PC OCC across all N repos (`sandbox merge -dir <sb>` or `--direct-merge`; `--resume` / `--abort-tx` on interrupted journal) |
| **Scenario C** *(Parallel Independent)* | Multi-agent/swarm parallel tasks targeting independent features or disjoint scopes | Separate isolated sandbox per worker (`-name <worker>-<task>`) | Each worker runs `realize.exe -sandbox <own_sb> ...` | Pre-flight `sandbox check-conflicts <sb1> <sb2>` (direct + Cospan) before merging each independently |

---

### 1A. Scenario A — Single-Repo / Single-Family Sandbox Workflow

1. **Create Scoped Sandbox:**
   ```bash
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox create -dir c:\aCogSpaceSeed\00flow\unilangunichip\nautilus -name laso-ws1 -scope 81000-active-source -q
   ```
   - Supports repeatable `-scope <p1> -scope <p2>` (relative to `-dir`), `--from-worktree` (overlays uncommitted source edits, including on unborn 0-commit repos), and `--force-replace`.
   - Atomically pins baseline commits in `<origin>/.git/objects/info/sandbox-pins/` so concurrent `vkey-git gc` never prunes active sandbox ODB alternates.
2. **Edit & Test Inside Sandbox (`realize.exe -sandbox`):**
   ```bash
   C:\aCogSpaceSeed\00flow\forge\96000-internal-executables\realize.exe -sandbox C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\laso-ws1 -workspace nautilus -test
   ```
   - Make edits directly inside `C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\laso-ws1`.
3. **Wait-Free Inspection (`status`, `diff`, `list`):**
   ```bash
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox status -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\laso-ws1
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox diff -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\laso-ws1
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox diff -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\laso-ws1 --since-checkpoint
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox list
   ```
   - `status`, `diff`, `history`, `list`, `check-conflicts`, and `merge --dry-run` are **100% wait-free lock-free readers** (zero OS locks, zero index/HEAD mutation). `diff` emits bounded 3-line-context Myers unified diff hunks (`<= 384 KiB` zero-GC scratch).
4. **In-Sandbox Checkpoints & Undoable Rollback:**
   ```bash
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox checkpoint -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\laso-ws1 -m "step 1 tests pass" -q
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox history -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\laso-ws1
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox rollback -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\laso-ws1 --to latest -q
   ```
   - Checkpoints live strictly inside `.vkeysandbox` (origin still receives one clean commit on `merge`), skip unchanged trees and sensitive/oversized files, and `rollback` automatically saves an undoable pre-rollback safety checkpoint (`--no-checkpoint` to skip).
5. **Parallel Conflict Pre-Flight (Scenario C Multi-Agent Swarms):**
   ```bash
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox check-conflicts <sandbox_path_1> <sandbox_path_2>
   ```
   - Exits code `2` if concurrent sandboxes have direct file collisions or transitive Cospan dependency-cone overlaps.
6. **Conflict-Aware 3-Way Merge-Back (`--branch` OCC or `--direct-merge`):**
   ```bash
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox merge -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\laso-ws1 -branch feat/laso-ws1
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox merge -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\laso-ws1 --direct-merge
   ```
   - **Default (`-branch <name>` or auto `slice/<id>-updates`):** 100% lock-free OCC pure-ODB 3-way merge + `WriteRefCAS` — **never runs `Checkout` or touches the origin working tree/index**.
   - **`--direct-merge`:** Acquires narrow sorted-order `.git/vkey-locks/worktree.anchor` coordinated with `vkey construct preserve`, preserves exact file modes (`0755` / Windows `0444`), fails closed on dirty worktrees (`--allow-dirty`), unmapped files (`--unmapped=fail|warn|skip`), or 3-way conflicts (exit `2`; never pass `--force-overwrite` without explicit user consent).
7. **Discard Sandbox & Prune Expired Scratch Sandboxes:**
   ```bash
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox discard -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\laso-ws1 -q
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox gc --max-age 24h --dry-run
   ```
   - `discard` performs an atomic `.reaping/` tombstone rename, unlinks origin `sandbox-pins`, and removes the sandbox cleanly.

---

### 1B. Scenario B — Multi-Repo Coordinated Sandbox Workflow (`schema_version = 2`)

When a refactor spans **2+ separate Git repositories** (including mixed `SHA-1` and `White3` repos) that must compile and pass tests together before landing:

1. **Create Unified Multi-Repo Sandbox (`-workspaces`, `-anchor`, or `-manifest`):**
   ```bash
   # Monorepo workspace auto-discovery (discovers enclosing Git repos, auto-coalesces same-family siblings, writes .skim-sandbox/overlay.go.work):
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox create -name cross-stack-fix -workspaces plinth-core,hostos,skim-sandbox -q

   # Or explicit Windows-drive-safe repeatable -anchor <dir>[:<scope1,scope2>][@<mount>]:
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox create -name cross-stack-fix -anchor c:\aCogSpaceSeed\00flow\plinth\plinth-core@00flow/plinth/plinth-core -anchor c:\aCogSpaceSeed\00ulib\substrate\hostos:81000-active-source@00ulib/substrate/hostos -anchor c:\aCogSpaceSeed\00skim\skim:skim-sandbox@00skim/skim -q
   ```
   - Provisions native-hash per-anchor zero-copy ODBs under `.vkeysandbox/anchors/<anchor_id>/` and generates `<sandbox>/.skim-sandbox/overlay.go.work` (`use` + `replace` overrides closing transitive diamond-`replace` split-brain).
2. **Build & Test Coordinated Changes Together:**
   ```bash
   C:\aCogSpaceSeed\00flow\forge\96000-internal-executables\realize.exe -sandbox C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\cross-stack-fix -workspace hostos,skim-sandbox -test
   ```
3. **Cross-Repo Inspection, Anchor-Filtered Diffs, Super-Checkpoints, & Rollback:**
   ```bash
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox status -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\cross-stack-fix
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox checkpoint -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\cross-stack-fix -m "plinth+hostos+sandbox green" -q
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox diff -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\cross-stack-fix --from baseline -anchor 00ulib-substrate-hostos
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox rollback -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\cross-stack-fix --to cp-0001 -anchor 00ulib-substrate-hostos -q
   ```
4. **Journaled 2PC Atomic Cross-Repo Merge & Teardown:**
   ```bash
   # Preview 3-way merge across all touched origin repos without mutating anything:
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox merge -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\cross-stack-fix --dry-run

   # Default lock-free OCC review-branch merge across all N repos (compensating 2PC via merge-journal.webnf):
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox merge -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\cross-stack-fix -branch feat/cross-stack-fix

   # Or narrow-fenced atomic 2PC direct working-tree merge (plus --resume / --abort-tx crash recovery if interrupted):
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox merge -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\cross-stack-fix --direct-merge

   # Tear down sandbox and remove all per-origin GC pins:
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox discard -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\cross-stack-fix -q
   ```

---

### 2. Cognitive Memory Protocol (Branching Reasoning)

To record key milestones or branch alternative hypotheses:

1. **Save Reasoning Checkpoint:**
   ```bash
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe memory save -dir c:\aCogSpaceSeed\00flow\unilangunichip\nautilus -key "hypothesis-simd-v1" -prompt "AVX-512 tensor optimization" -tags "simd,speedup" -content "Plan and test results..." -q
   ```
2. **Recall Checkpoint:**
   ```bash
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe memory recall -dir c:\aCogSpaceSeed\00flow\unilangunichip\nautilus -key "hypothesis-simd-v1"
   ```
3. **List Active Cognitive DAG:**
   ```bash
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe memory list -dir c:\aCogSpaceSeed\00flow\unilangunichip\nautilus
   ```
