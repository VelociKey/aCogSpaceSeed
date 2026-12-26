---
name: com.velocikey.vkeygit
displayName: vkeygit
description: >-
  Sovereign ephemeral scratch sandboxing (skim-sandbox mated engine), topological multi-repo merge-back, and quantum-safe cognitive DAG memory for Antigravity V2 LLM Agents (Gemini & Claude).
  Use to create isolated scratch worktrees for speculative coding and testing, inspect read-only live diffs, run parallel conflict pre-flights, merge back verified changes with 3-way conflict protection, or maintain branching cognitive memory without context token bloat.
---

# vkeygit: Ephemeral Sandboxing & Cognitive Memory Guide

`vkeygit.exe` (Nautilus-mated from `00skim/skim/vkey-git` + `00skim/skim/skim-sandbox`, with identical `sandbox` subcommands available in `vkey.exe sandbox` and standalone `skim-sandbox.exe`) provides Antigravity V2 agents with **hardened ephemeral worktree sandboxes** and **content-addressed cognitive DAG memory**.

---

## Autonomous CLI Execution Rules (CRITICAL FOR ALL AGENTS)

> [!IMPORTANT]
> **NEVER ask the user to type `/vkeygit` or `/vkeygit-sandbox-create` in the chat UI.**
> Those slash commands are user-facing triggers; **agents must always invoke the `vkeygit.exe` binary directly** via `run_command` using the full path `C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe` (or `C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkey.exe sandbox ...`).
>
> **3 Mandatory Invocation Rules on Windows (`pwsh`):**
> 1. **Do NOT quote the executable path:** Never run `"C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe" sandbox ...` (in `pwsh`, a quoted string at the start of a line without `&` causes `ParserError: Unexpected token 'sandbox'`). Always pass the unquoted path `C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe`.
> 2. **Always pass `-dir <workspace_dir>`:** `c:\aCogSpaceSeed` is a multi-repo root; pass the target workspace or family directory (e.g. `c:\aCogSpaceSeed\00flow\unilangunichip\nautilus` or a nested family member like `c:\aCogSpaceSeed\00skim\skim\vkey-git`, which automatically discovers its enclosing family `.git` root and rebases `-scope`).
> 3. **Always pass `-scope` relative to `-dir`:** Scope paths are matched relative to `-dir` (e.g. `-scope 81000-active-source`, NOT `-scope c:\aCogSpaceSeed\...`).

---

## Agent Operational Workflows

### 1. Ephemeral Sandbox Protocol (Safe Refactoring & Execution)

When the user asks for multi-file refactoring, compiler changes, or speculative testing:

1. **Create Sandbox:**
   ```bash
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox create -dir c:\aCogSpaceSeed\00flow\unilangunichip\nautilus -name laso-ws1 -scope 81000-active-source
   ```
   - Refuses overwriting existing sandboxes unless `--force-replace` is passed.
   - Blocks symlinks, `.git` / `hooks` traversal, and sensitive credential files (`*secret*`, `*.pem`, `*.key`, `.env`).
   - Use `--from-worktree` to project uncommitted working-tree changes from the source repo (default projects clean HEAD and warns on uncommitted files).
2. **Execute Autonomous Work Inside Sandbox:**
   * Make edits directly inside the sandbox path returned (`C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\<name>`).
   * If tests fail, iterate in the sandbox without polluting the user's primary workspace.
3. **Inspect Live Status, Diff, & Active Sandboxes (Zero-Touch Read-Only):**
   ```bash
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox status -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\laso-ws1
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox diff -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\laso-ws1
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox diff -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\laso-ws1 --since-checkpoint
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox list
   ```
   - `status`, `diff`, `history`, `list`, and `merge --dry-run` never mutate sandbox HEAD or index.
4. **In-Sandbox Checkpoints & Undoable Rollback (Long-Running Work):**
   ```bash
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox checkpoint -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\laso-ws1 -m "step 1 tests pass"
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox history -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\laso-ws1
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox rollback -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\laso-ws1
   ```
   - Checkpoints live strictly inside `.vkeysandbox` (origin repo still gets one clean squashed commit on `merge`), skip unchanged trees (no-op), exclude temporary secrets/oversized binaries, and `rollback` automatically saves an undoable pre-rollback safety checkpoint before restoring files.
5. **Parallel Conflict Pre-Flight (Multi-Agent Swarms):**
   ```bash
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox check-conflicts <sandbox_path_1> <sandbox_path_2>
   ```
   - Exits non-zero if two concurrent sandboxes mutate overlapping origin files.
5. **Conflict-Aware 3-Way Merge Back to Workspace:**
   ```bash
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox merge -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\laso-ws1 --direct-merge
   ```
   - Automatically detects origin HEAD drift and performs line-level 3-way merge when origin and sandbox touched disjoint hunks; fails closed on dirty origin worktree (`--allow-dirty` to override) or overlapping conflicts (never silently clobbers origin changes unless `--force-overwrite` is explicitly requested).
   - Without `--direct-merge`, creates a new review branch (`-branch <name>`) and refuses overwriting an existing branch.
6. **Discard Sandbox or Prune Expired Scratch Sandboxes:**
   ```bash
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox discard -dir C:\aCogSpaceSeed\00flow\hydrationcache\c0990-ephemeral-scratch\sandboxes\laso-ws1
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox gc --max-age 24h --dry-run
   ```

---

### 2. Cognitive Memory Protocol (Branching Reasoning)

To record key milestones or branch alternative hypotheses:

1. **Save Reasoning Checkpoint:**
   ```bash
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe memory save -dir c:\aCogSpaceSeed\00flow\unilangunichip\nautilus -key "hypothesis-simd-v1" -prompt "AVX-512 tensor optimization" -tags "simd,speedup" -content "Plan and test results..."
   ```
2. **Recall Checkpoint:**
   ```bash
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe memory recall -dir c:\aCogSpaceSeed\00flow\unilangunichip\nautilus -key "hypothesis-simd-v1"
   ```
3. **List Active Cognitive DAG:**
   ```bash
   C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe memory list -dir c:\aCogSpaceSeed\00flow\unilangunichip\nautilus
   ```
