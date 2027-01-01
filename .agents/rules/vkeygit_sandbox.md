# Sovereign Agent Sandboxing & Cognitive Memory Governance Rule

> [!IMPORTANT]
> **RULE: SPECULATIVE MODIFICATIONS MUST USE EPHEMERAL SANDBOXES (`com.velocikey.vkeygit` / `skim-sandbox` v2.0)**

1. **Scenario A / B / C Selection Contract (Zero Active Workspace Blast Radius):**
   When executing multi-file refactors, experimental compiler optimizations, or risky AST mutations, agents MUST select the matching ephemeral sandbox topology under `~/.velocikey/sandboxes/` (`%USERPROFILE%\.velocikey\sandboxes\`; `00flow/hydrationcache/c0990-ephemeral-scratch/sandboxes/` was the legacy pre-v2 path):

   | Scenario | When Agent MUST Choose It | Creation Command | Build / Test | Merge Protocol |
   | :--- | :--- | :--- | :--- | :--- |
   | **Scenario A** *(Single Repo / 1 Family)* | Edits confined to 1 Git repo or multiple workspaces inside 1 family repo (e.g., `vkey-git` + `skim-sandbox` in `00skim/skim`) | `C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox create -dir <repo_or_ws> -name <id> -scope <rel1,rel2> -q` | `realize.exe -sandbox <sb> -workspace <ws> -test` | Default 100% lock-free OCC review branch (`sandbox merge -dir <sb>`) or narrow-fenced `--direct-merge` |
   | **Scenario B** *(Unified Multi-Repo)* | Coordinated refactor crossing 2+ separate Git repos with shared API/type changes that must compile and test together (e.g., `plinth-core` + `hostos` + `skim-sandbox`) | `C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox create -name <id> -workspaces plinth-core,hostos,skim-sandbox -q` *(or repeatable `-anchor <dir>[:<scope>][@<mount>]` or `-manifest <file.slice.webnf>`)* | `realize.exe -sandbox <sb> -workspace plinth-core,hostos,skim-sandbox -test` *(forced `-stage-only`)* | Atomic/compensating 2PC OCC across all N repos (`sandbox merge -dir <sb>` or `--direct-merge`; `--resume` / `--abort-tx` on interrupted journal) |
   | **Scenario C** *(Parallel Independent)* | Multi-agent/swarm parallel tasks targeting independent features or disjoint scopes | Separate isolated sandbox per worker (`-name <worker>-<task>`) | Each worker runs `realize.exe -sandbox <own_sb> ...` | Pre-flight `sandbox check-conflicts <sb1> <sb2>` (direct + Cospan dependency cone) before merging each independently |

2. **Autonomous Fail-Closed CLI Rules (Never Delegate to User Chat):**
   - **DO NOT** ask the user to type `/vkeygit` or `/vkeygit-sandbox-create` in chat. Execute `C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe` (or `vkey.exe sandbox`) directly via `run_command`.
   - **NO QUOTES AROUND EXECUTABLE PATH:** Never wrap `C:\aCogSpaceSeed\...\vkeygit.exe` in quotes (`pwsh` raises `ParserError: Unexpected token 'sandbox'`).
   - **FAIL-CLOSED FLAG VALIDATION:** Duplicate `-dir` flags, conflicting `-dir` + positional paths, unknown `--flags`, and empty `-scope ""` / `-scope ","` fail closed with exit code `1`. Use repeatable `-scope <p1> -scope <p2>` (relative to `-dir`) for Scenario A, and `-workspaces <ws1,ws2>` or Windows-drive-safe repeatable `-anchor <dir>[:<scope1,scope2>][@<mount>]` (`file:///C:/...`, `C:\...`, or POSIX paths) for Scenario B. Sibling workspaces in the same family repo auto-coalesce into one native-hash anchor (`SHA-1` or `White3`).

3. **In-Sandbox Build & Test Isolation (`realize.exe -sandbox`):**
   - Run all builds and tests inside a sandbox via `C:\aCogSpaceSeed\00flow\forge\96000-internal-executables\realize.exe -sandbox <sandbox_path> -workspace <ws1,ws2> -test` (or `SOVEREIGN_SANDBOX_DIR=<sandbox_path>`).
   - `-sandbox` automatically enforces `-stage-only` (`OutputDestination = "workspace"`), disables rollback clobbering, isolates `GOCACHE`/`GOPATH`/`TMP`/manifests inside `<sandbox>/.skim-sandbox/cache/`, and binds `<sandbox>/.skim-sandbox/overlay.go.work` (`use` + `replace`) through Nautilus Border 1 `GOWORK` Step 1a-overlay so transitive diamond dependencies resolve strictly to the sandbox. Never run raw `go test` and never pass `-promote-staged` or `-savebase` with `-sandbox`.

4. **Wait-Free Inspection, Super-Checkpoints, & Undoable Rollback:**
   - `sandbox status`, `sandbox diff`, `sandbox history`, `sandbox list`, and `sandbox check-conflicts` are **100% wait-free lock-free readers** (zero OS locks, zero index/HEAD mutation, safe alongside concurrent writers). Use `-anchor <id>` on `status`, `diff`, `history`, or `rollback` to filter a single anchor in Scenario B.
   - Save green milestones during multi-step work via `vkeygit.exe sandbox checkpoint -dir <sandbox_path> -m "<milestone>" -q` (`cp2` super-checkpoint vector across all modified anchors; skips secrets and oversized binaries). Restore via `vkeygit.exe sandbox rollback -dir <sandbox_path> [--to <latest|baseline|cp-XXXX>] [-anchor <id>] -q` (automatically saves an undoable pre-rollback safety checkpoint unless `--no-checkpoint` is passed).

5. **Lock-Free OCC & Cross-Repo 2PC Merge-Back:**
   - **Default Review-Branch Merge (`sandbox merge -dir <sandbox_path> [-branch <name>]`):** 100% lock-free Optimistic Concurrency Control (pure-ODB 3-way `Diff3LineMerge` + security firewall + `WriteRefCAS` with zero `Checkout` and zero origin working-tree/index mutation).
   - **Direct Working-Tree Merge (`sandbox merge -dir <sandbox_path> --direct-merge`):** Acquires narrow sorted-order persistent `L2` `.git/vkey-locks/worktree.anchor` fences coordinated with `vkey construct preserve`, preserves exact file modes (`0755` / Windows `0444`), and commits via `WriteRefCAS`.
   - **Multi-Repo 2PC Atomicity & Recovery:** Scenario B merges write a durable `.vkeysandbox/slice/merge-journal.webnf` and commit/compensate atomically across all N origin repos; recover an interrupted transaction via `sandbox merge -dir <sandbox_path> --resume` or `--abort-tx`. `--force-overwrite` is strictly prohibited without explicit user consent.

6. **Clean Teardown & Origin GC Pin Hygiene:**
   - `Create` registers atomic `<origin>/.git/objects/info/sandbox-pins/<sandboxID>.<anchorID>.pin` roots so concurrent `vkey-git gc` never prunes active ODB alternates.
   - Always tear down completed or abandoned sandboxes via `C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe sandbox discard -dir <sandbox_path> -q` (atomic `.reaping/` tombstone rename + `.pin` unlink + full directory removal) and prune stale sandboxes via `sandbox gc --max-age 24h [-q]`.

7. **Cognitive Memory Preservation:**
   - Seal key architectural decisions, milestone plans, and differential profiling scorecards into the quantum-safe cognitive DAG via `C:\aCogSpaceSeed\00flow\forge\97000-internal-toolchains\vkeygit.exe memory save -dir <workspace_repo_root> -key <key> -tags <tags> -content <text> -q`.
