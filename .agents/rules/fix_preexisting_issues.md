# Sovereign Rule: Fix Pre-Existing Issues Immediately (Zero-Postponement)

> **Scope:** Applicable to all sovereign fleet workspaces (`00flow`, `00floo`, `00ulib`, `00skim`, `00xper`, and root `aCogSpaceSeed`).  
> **Precedence:** Hard Invariant #18 in `AGENTS.md`.

---

<hard_invariants>
## 1. Zero-Postponement Invariants

1. **FIX ON CONTACT — ZERO NEBULOUS DEFERRAL:** Whenever an agent encounters a pre-existing build error, failing test, blast-radius stratum failure (`realize.exe`), static audit violation (`slog-check` / `audit-imports`), corrupted Git/index state, or broken manifest during execution, the agent MUST diagnose and fix it immediately rather than dismissing it as "unrelated / pre-existing" or postponing it to a future task.
2. **SOVEREIGN REMEDIATION RAILS:** Apply fixes using standard sovereign rails — isolated `vkeygit.exe sandbox`, `realize.exe -test`, static compliance audits, and `vkey.exe construct preserve` to `zenith` — so the full affected build/test blast radius verifies 100% green before reporting completion.
3. **NARROW EXPLICIT EXCEPTIONS ONLY:** An agent may pause instead of fixing a discovered pre-existing issue ONLY if:
   - The user explicitly placed that exact workspace/file on a **ZERO-TOUCH** list for the current request (report the exact failing file/symbol and ask to lift the restriction immediately); OR
   - Fixing it requires credentials, destructive data deletion, or an architectural choice with multiple valid designs that requires user input.

Never bury a failure as a footnote and walk away.
</hard_invariants>
