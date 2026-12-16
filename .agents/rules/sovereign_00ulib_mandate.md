# Sovereign 00ulib Mandate & Zero-`stdcompat` Policy

> [!CAUTION]
> **STRICT PROHIBITION AGAINST `stdcompat` AND BYPASSING `00ulib`**  
> `00ulib/substrate/stdcompat/` is a quarantined legacy bridge that exists solely to avoid breaking unmigrated external code. It MUST NOT be used by new code, and MUST NOT be relied upon by active fleet binaries (`vkey.exe`, `nautilus.exe`, `realize.exe`, `vkeygit.exe`, etc.). Do NOT attempt to "fix" or optimize `stdcompat` for production binaries — instead, replace the legacy Go stdlib import with the direct `00ulib` library below. Applications must exclusively call `00ulib`, and `00ulib` libraries are the sole callers of Single-Door `plinth/osdoor`.

---

## Authoritative 1:1 `00ulib` Replacement Matrix

| Forbidden Go Stdlib Import (non-test sovereign code) | Authoritative Sovereign Replacement |
| :--- | :--- |
| `crypto/tls` | `sov.fleet/substrate/net/81000-active-source/sovtls` |
| `crypto/aes`, `crypto/cipher` | `sov.fleet/crypto/sovaead/81000-active-source` |
| `crypto/ecdh` | `sov.fleet/crypto/sovecdh/81000-active-source` |
| `crypto/hkdf`, `crypto/hmac` | `sov.fleet/crypto/sovkdf/81000-active-source` |
| `crypto/rsa` | `sov.fleet/crypto/sovrsa/81000-active-source` |
| `crypto/ecdsa`, `crypto/elliptic` | `sov.fleet/crypto/sovecdsa/81000-active-source` (and `fastcrypto/eccurve`) |
| `crypto/ed25519` | `sov.fleet/crypto/soveddsa/81000-active-source` |
| `crypto/x509`, `crypto/x509/pkix` | `sov.fleet/substrate/fastcrypto/81000-active-source/x509slab` |
| `crypto/sha256`, `crypto/sha512`, `crypto/sha1`, `crypto/md5` | `sov.fleet/substrate/fastcrypto/81000-active-source` (`Sum256`, `Sum512`, `Sum1`) and `sovkdf` |
| `crypto/subtle` | `sov.fleet/substrate/fastcrypto/81000-active-source` (`ConstantTimeEqual`) |
| `crypto/rand` | `sov.fleet/substrate/fastcrypto/81000-active-source` (`FillEntropy`) / `sov.fleet/substrate/hostos/81000-active-source` (`ReadEntropy`) |
| `encoding/asn1`, `encoding/json` | `sov.fleet/wire/sovwire/81000-active-source` |
| `encoding/hex`, `encoding/base64`, `strconv` | `sov.fleet/substrate/fastconv/81000-active-source` |
| `encoding/pem` | `sov.fleet/substrate/fastcrypto/81000-active-source/x509slab` (`DecodePEMBlocks`) |
| `math/big` | Extended-Go native `uint256`/`uint512`/`uint1024`/`uint2048`/`uint4096` (`sov.fleet/math/precision` or direct) |
| `net/http`, `net/url` | `sov.fleet/substrate/net/81000-active-source/netlibrary` and `uri` |
| `net`, `net/netip` | `sov.fleet/substrate/net/81000-active-source/dialer` (`SovConn`) |
| `os` (env, process, cwd, filesystem/temp) | `sov.fleet/substrate/hostos/81000-active-source` and `00ulib` filesystem/storage libraries (which route strictly through Single-Door `sov.fleet/plinth/81000-active-source/osdoor`) |
| `compress/zlib` | `sov.fleet/substrate/codecs/81000-active-source/sovzlib` |
| `compress/zstd`, `compress/flate` | `sov.fleet/wire/sovzstd/81000-active-source` |
| `compress/gzip`, `archive/tar`, `archive/zip` | `sov.fleet/substrate/codecs/81000-active-source/archiveguard` |
| `log/slog` | `sov.fleet/substrate/fastlog/81000-active-source` |
| `regexp` | `sov.fleet/substrate/codecs/81000-active-source/sovnfa` |
| `sort` | `sov.fleet/substrate/fastsort/81000-active-source` |

---

## Tiered Acyclic Module Topology (Must Never Cycle)

> **Single-Door Reference:** [plinth-single-door-architecture.md](file:///C:/aCogSpaceSeed/000ALL/cognition/00000-knowledge-foundations/120-system-architecture/plinth-single-door-architecture.md). Applications call `00ulib` libraries exclusively, and `00ulib` interfaces with Plinth strictly through Single-Door `sov.fleet/plinth/81000-active-source/osdoor` (while pure compute `00ulib` Tier 0 remains zero-Plinth).

1. **Tier -1 (`00flow/plinth/plinth-pal`):** Host OS/hardware PAL (`pal/net`, `pal/entropy`, `pal/fs`, `pal/clock`, `pal/proc`) — zero external `sov.fleet/*` dependencies; internal to Plinth only.
2. **Tier 0 (`00flow/plinth/plinth-core` Single-Door `osdoor`):** `sov.fleet/plinth/81000-active-source/osdoor` is Plinth's sole external door; internally delegates to `plinth-core/{nal,sal,sys,compute,attest}` -> `plinth-pal`.
3. **Tier 0A/0B (`00ulib` Pure Compute & Crypto):** Pure compute (`fastbytes`, `fastconv`, `fastsort`, `fastlog`, `sovwire`, `fastcrypto` pure primitives, `00ulib/crypto/*`) remains zero-Plinth or routes entropy strictly through `00ulib` -> `plinth/osdoor`.
4. **Tier 1 (`00ulib` Host-Backed Libraries):** `00ulib/substrate/hostos`, `00ulib/substrate/net` (`dialer`, `sovtls`, `tlsguard`, `transport`, `netlibrary`, `wire`), `00ulib/substrate/concurrency`, `00ulib/substrate/addressspace`, etc. — **the ONLY layer permitted to import `sov.fleet/plinth/81000-active-source/osdoor`** (binding Tier 0A/0B pure libraries as needed).
5. **Tier 2 (Applications):** `00skim/skim/vkey-git`, `00flow/fab-aides`, and all downstream fleet applications (including wrappers such as `plinth/posix`) — **MUST call `00ulib` libraries exclusively** and MUST NEVER directly import `plinth/osdoor`, other `plinth/*` internals, `plinth-pal`, or Go stdlib `os`.

---

## Enforcement Layers

1. **Static Audit (`vkey inspect audit-imports`):** Flags `FORBIDDEN_STDLIB_BYPASS_00ULIB` on any banned stdlib import in enforced sovereign workspaces (`00flow/fab-aides`, `00skim/skim/vkey-git`, `00ulib/crypto`, `00ulib/substrate/fastcrypto`, `00ulib/substrate/net`).
2. **Compile-Time Compiler Gate (`workspace.harness` `forbid_stdcompat` -> Nautilus Border 1):** Causes `nautilus.exe` to reject any transitive resolution into forbidden `00ulib/substrate/stdcompat/<pkg>` directories with `BORDER1_FORBIDDEN_STDCOMPAT_RESOLUTION`.
3. **Zero Direct `os.*`, `plinth*`, or Windows Temp in Applications Outside `00flow/plinth/` & `00ulib/`:** Non-test application code outside `00flow/plinth/` and `00ulib/` MUST NOT introduce or persist direct `os.*` filesystem, environment, process, or temp calls (`os.Stat`, `os.ReadDir`, `os.ReadFile`, `os.WriteFile`, `os.Open`, `os.MkdirAll`, `os.MkdirTemp`, `os.Getenv`, etc.) and MUST NOT bypass `00ulib` to import `plinth/osdoor`, other `plinth/*` packages, or `plinth-pal` directly. Route all filesystem, network, TLS, environment, process, and scratch operations through `00ulib` libraries (which talk to Single-Door `plinth/osdoor`), and place all ephemeral artifacts strictly in workspace `cnnnn` / `00flow/hydrationcache/c0990-ephemeral-scratch/` directories rather than OS Temp (`%TEMP%`/`/tmp`).
