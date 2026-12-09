# Sovereign 00ulib Mandate & Zero-`stdcompat` Policy

> [!CAUTION]
> **STRICT PROHIBITION AGAINST `stdcompat` AND BYPASSING `00ulib`**  
> `00ulib/substrate/stdcompat/` is a quarantined legacy bridge that exists solely to avoid breaking unmigrated external code. It MUST NOT be used by new code, and MUST NOT be relied upon by active fleet binaries (`vkey.exe`, `nautilus.exe`, `realize.exe`, `vkeygit.exe`, etc.). Do NOT attempt to "fix" or optimize `stdcompat` for production binaries — instead, replace the legacy Go stdlib import with the direct `00ulib` / `plinth-pal` package below.

---

## Authoritative 1:1 `00ulib` & `plinth-pal` Replacement Matrix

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
| `crypto/rand` | `sov.fleet/substrate/fastcrypto/81000-active-source` (`FillEntropy`) / `sov.fleet/plinth-pal/81000-active-source/pal/entropy` |
| `encoding/asn1`, `encoding/json` | `sov.fleet/wire/sovwire/81000-active-source` |
| `encoding/hex`, `encoding/base64`, `strconv` | `sov.fleet/substrate/fastconv/81000-active-source` |
| `encoding/pem` | `sov.fleet/substrate/fastcrypto/81000-active-source/x509slab` (`DecodePEMBlocks`) |
| `math/big` | Extended-Go native `uint256`/`uint512`/`uint1024`/`uint2048`/`uint4096` (`sov.fleet/math/precision` or direct) |
| `net/http`, `net/url` | `sov.fleet/substrate/net/81000-active-source/netlibrary` and `uri` |
| `net`, `net/netip` | `sov.fleet/substrate/net/81000-active-source/dialer` (`SovConn`) + `sov.fleet/plinth-pal/81000-active-source/pal/net` |
| `compress/zlib` | `sov.fleet/substrate/codecs/81000-active-source/sovzlib` |
| `compress/zstd`, `compress/flate` | `sov.fleet/wire/sovzstd/81000-active-source` |
| `compress/gzip`, `archive/tar`, `archive/zip` | `sov.fleet/substrate/codecs/81000-active-source/archiveguard` |
| `log/slog` | `sov.fleet/substrate/fastlog/81000-active-source` |
| `regexp` | `sov.fleet/substrate/codecs/81000-active-source/sovnfa` |
| `sort` | `sov.fleet/substrate/fastsort/81000-active-source` |

---

## Tiered Acyclic Module Topology (Must Never Cycle)

> **Option A Roadmap Reference:** [plinth-single-door-architecture.md](file:///C:/aCogSpaceSeed/000ALL/cognition/00000-knowledge-foundations/120-system-architecture/plinth-single-door-architecture.md). During Stages 1–4 (while reverse Tier 1 dependencies in `plinth-core` and `plinth-hal` are removed), Tier 1 `00ulib` continues targeting `pal` (`Tier -1`); starting Stage 5, all host-backed `00ulib` libraries target `plinth-core` as Plinth's sole external door, while pure compute (`00ulib` Tier 0) remains dependency-free below `plinth-core`.

1. **Tier -1:** `00flow/plinth/pal` (`pal/net`, `pal/entropy`, `pal/fs`, `pal/clock`, `pal/proc`) — zero external `sov.fleet/*` dependencies.
2. **Tier 0A:** `00ulib/wire/sovwire`, `00ulib/substrate/fastconv`, `00ulib/substrate/fastbytes`, `00ulib/substrate/fastlog`, `00ulib/substrate/fastcrypto` (`Sum*`, `ConstantTimeEqual`, `FillEntropy`, `eccurve`, `x509slab`, `keyhygiene`). `fastcrypto` MUST NEVER import `sov.fleet/crypto/*`.
3. **Tier 0B:** `00ulib/crypto/*` (`sovkdf`, `sovaead`, `sovecdh`, `sovecdsa`, `soveddsa`, `sovrsa`, `sovargon2`, `sovmerkle`) — may import Tier -1 `pal/entropy` and Tier 0A `fastconv`/`fastcrypto/eccurve`.
4. **Tier 1:** `00ulib/substrate/net` (`dialer`, `sovtls`, `tlsguard`, `transport`, `netlibrary`, `wire`) — binds Tier 0A (`x509slab`, `fastcrypto`, `fastconv`, `fastlog`) and Tier 0B (`sovaead`, `sovecdh`, `sovkdf`, `sovrsa`, `sovecdsa`, `soveddsa`).
5. **Tier 2:** `00skim/skim/vkey-git`, `00flow/fab-aides`, and downstream fleet applications.

---

## Enforcement Layers

1. **Static Audit (`vkey inspect audit-imports`):** Flags `FORBIDDEN_STDLIB_BYPASS_00ULIB` on any banned stdlib import in enforced sovereign workspaces (`00flow/fab-aides`, `00skim/skim/vkey-git`, `00ulib/crypto`, `00ulib/substrate/fastcrypto`, `00ulib/substrate/net`).
2. **Compile-Time Compiler Gate (`workspace.harness` `forbid_stdcompat` -> Nautilus Border 1):** Causes `nautilus.exe` to reject any transitive resolution into forbidden `00ulib/substrate/stdcompat/<pkg>` directories with `BORDER1_FORBIDDEN_STDCOMPAT_RESOLUTION`.
3. **Zero Direct `os.*` Calls & Zero Windows Temp Outside `plinth` (`pal`/`hal`):** Non-test sovereign fleet code outside `00flow/plinth/` MUST NOT introduce or persist direct `os.*` filesystem, environment, process, or temp calls (`os.Stat`, `os.ReadDir`, `os.ReadFile`, `os.WriteFile`, `os.Open`, `os.MkdirAll`, `os.MkdirTemp`, `os.Getenv`, etc.). Route all filesystem/env/scratch operations through `00flow/plinth/filesystem/addressspace` (`StatPath`, `ReadDirEntries`, `ReadFileExtent`, `WriteFileExtent`, `EnsureDirAll`, `RemoveAllPath`, `RenamePath`) and `00flow/plinth/pal` (`pal/sys`, `pal/proc`, `pal/fs`, `pal/net`), and place all ephemeral artifacts strictly in workspace `cnnnn` / `00flow/hydrationcache/c0990-ephemeral-scratch/` directories rather than OS Temp (`%TEMP%`/`/tmp`).
