# Adversarial-by-Default Plinth Security & PAL-Only OS Isolation

> [!IMPORTANT]
> **Hard Invariant #15 Contract for AI Agents (Gemini & Claude)**  
> This contract governs all networking, cryptography, certificate validation, randomness, and OS abstraction across the VelociKey sovereign software fleet.

---

## 1. Adversarial-by-Default / Fail-Closed Security

Never implement a "happy path" that assumes peers, DNS responders, networks, roots, URLs, or entropy sources are benign:

1. **Fail Closed on Missing or Unverified Security State:**
   - Never default certificate/SPKI pin verifiers to permissive (`strict = false`) or return `nil` on unpinned peers when `InsecureSkipVerify` is set.
   - Never synthesize cryptographic keys, nonces, or session IDs from predictable fallbacks (e.g. `time.Now().UnixNano()`, `Getpid()`, constants). If OS CSPRNG (`pal/entropy`) fails, **fail closed** (return an explicit error or abort).
   - Never downgrade silently from HTTPS/TLS to cleartext HTTP outside explicitly permitted loopback test fixtures.
2. **Validate Every Network & Cryptographic Input:**
   - Enforce L3/L4 egress policies (`SovereignPacketFilter`, IMDS/link-local denial) inside `plinth-core/nal` BEFORE dialing any socket (`DialTCP` / `DialUDP`), evaluating every resolved IP unless the caller holds an explicit capability (e.g. `CapCloudMetadata`).
   - Validate DNS transaction IDs (CSPRNG), Question section echoes, `TC=1` truncation, and Bailiwick bounds on every DNS response.
   - Subtract OS-revoked/disallowed certificates (e.g. Windows `"Disallowed"` store) before trusting any system root bundle.

---

## 2. Plinth-Owned Non-Bypassable Security

Applications (`00skim/*`, `fab-aides`, POSIX wrappers) and `00ulib` facades MUST NOT re-implement TLS 1.3, X.509 validation, PQ KEMs, or SSRF firewalls to work around missing Plinth guarantees:

- All security enforcement lives inside platform-agnostic **`plinth-core/nal` behind Single-Door `plinth-core/osdoor`**.
- Storage and networked files use unified **`plinth-core/sal`** (local extents via `pal/{fs,vm}`, networked extents via `plinth-core/nal` -> `pal/net`), with `osdoor` acting strictly as a thin Single-Door boundary.

---

## 3. Strict PAL-Only OS Isolation

`00flow/plinth/pal` is the **SOLE** location permitted to contain:
- OS-specific `//go:build` files (`windows`, `linux`, `darwin`, `!windows`),
- Raw OS syscalls or Win32/POSIX extern declarations,
- Direct OS platform branching (`runtime.GOOS`).

All layers above `pal` — including `plinth-core` (`nal`, `sal`, `osdoor`, `kernel`, `siliconprof`), `plinth-conduit`, `00ulib`, and applications — MUST remain 100% platform-agnostic and query platform traits or invoke OS primitives strictly through `pal` (or `osdoor` for `00ulib`+apps).
