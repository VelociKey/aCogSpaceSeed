# VelociKey™ Redoubt Defensive Falsification & Containment Guardrails

> [!IMPORTANT]
> **Family Rule for `00xper/redoubt/` (Promotion Target: `00floo/redoubt/`)**  
> Authoritative charter: @00xper/redoubt/AGENTS.md  
> Architecture: [family_architecture.md](file:///C:/aCogSpaceSeed/00xper/redoubt/redoubt-info/00000-knowledge-foundations/120-system-architecture/family_architecture.md)

When working anywhere under `00xper/redoubt/`, follow these 6 invariants:

1. **Authorized Defensive Scope Only:** Test only first-party VelociKey binaries on local loopback (`127.0.0.1:0`), ephemeral temp dirs, and isolated `agentbox` sandboxes (non-loopback targets require a signed `.webnf` Target Authorization Manifest). Never target unowned third-party hosts, live cloud IMDS endpoints, or bypass access controls/CAPTCHAs.
2. **Benign-Canary & Fail-Closed Contracts:** Use harmless canary sentinels (`CANARY_SECRET_MARKER`, `CANARY_TOOL_CALL`, `../canary_outside_root.txt`, `127.0.0.1:<ephemeral_port>`) and `(InvariantID, BenignCanary, ExpectedDenyDecision)` assertions. Never author weaponized exploits, shellcode, reverse shells, credential stealers, or destructive payloads.
3. **Real Boundary Discipline:** Attack real OS/socket/IPC/MCP boundaries — zero in-process Plinth mocking and zero synthetic `"100.0%"` scorecards.
4. **Tier-2 Single-Door Purity:** Stay strictly outside `00flow/plinth/`; consume `00ulib` exclusively through Single-Door `plinth/osdoor`; never import `plinth-private` or `plinth-pal`.
5. **Grammar/IR-Driven Inputs & Canonical Output:** Generate vectors from `.webnf` grammars, Nautilus Border-1 IR, `nontrivial` taint graphs, and deterministic SplitMix64 seeds (zero `math/rand`, zero CVE exploit wordlists). Emit `.webnf` + `fastlog` in core (zero `fmt`, `strconv`, `log/slog`, `encoding/json`, or `json:` tags) and wire `hostos.StartSiliconProfileFromEnv()`.
6. **Anti-Fabrication & Cryptosealed Provenance:** Every failure emits a minimal deterministic replayable counterexample; every passing receipt is `White3`/STARK cryptosealed and constant-time verified.
