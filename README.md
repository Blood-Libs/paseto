# paseto

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/paseto/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/paseto/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/paseto@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/paseto/](https://blood-libs.github.io/paseto/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Security & Crypto

> CI-verified on BIR VM + native LLVM x86_64. Benchmark vs Rust `1.101` queued for suite `v0.34.0`.
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) implementation of **PASETO** (Platform-Agnostic Security Tokens)
versions **v4** (`v4.local`, `v4.public`) and **v2** (`v2.local`, `v2.public`),
**PASERK** key serialization and IDs (`k4.*`, `k2.*`), Pre-Authentication Encoding (PAE),
and structured JSON `Claims` & `Footer` validation — ported from Rust's `pasetors 0.9.1`.

- **`caps: []`** (zero OS capabilities, no hidden clock or RNG syscalls)
- **`0 unsafe`**, **`0 extern service`**, **`0` external Blood dependencies** (`std` only)
- **Freestanding `wasm32-unknown-unknown` compatible** (0 host imports)
- **Zero-allocation hot paths** verified by `@budget(max_heap_allocs: 0)` proofs
- **DSE-proof stack wiping** on derived keys, subkeys, nonces, and intermediate buffers

> **Note:** Pre-alpha, unaudited cryptography — do not deploy in high-assurance production
> without an independent security audit.

## Installation

Add `paseto` to your `package.blood` dependencies:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [Dep { name: "paseto", caps: [] }]
    caps: []
}
```

## Quick Start

### PASETO `v4.local` (Authenticated Encryption)

```blood
let key: [u8; 32] = ...   // 32-byte symmetric key
let nonce: [u8; 32] = ... // 32-byte CSPRNG nonce supplied by caller
let sk = paseto.SymmetricKey.from_array(.V4, key)

let token: str = paseto.v4_local_encrypt_with_nonce(
    sk,
    nonce,
    "{\"data\":\"secret\",\"exp\":\"2035-01-01T00:00:00Z\"}",
    b"{\"kid\":\"k4.lid.example\"}",
    b"implicit-context",
)?

let untrusted = paseto.UntrustedToken.parse_v4_local(token)?
let trusted = paseto.v4_local_decrypt(
    sk,
    untrusted,
    .Some(b"{\"kid\":\"k4.lid.example\"}"),
    b"implicit-context",
)?
assert trusted.payload() == "{\"data\":\"secret\",\"exp\":\"2035-01-01T00:00:00Z\"}"
```

### PASETO `v4.public` (Ed25519 Signatures) + Claims Validation

```blood
let kp = paseto.AsymmetricKeyPair.from_seed(.V4, seed32)?
let pid = paseto.PaserkId.from_public(kp.public_key)?

let footer = paseto.Footer.new()
footer.key_id(pid)
let footer_json = footer.to_json_str()

let now: i64 = 1_750_000_000i64
let claims = paseto.Claims.new_at(now)?
claims.issuer("auth.example")?
claims.subject("user-42")?
claims.add_additional_str("role", "admin")?

let token = paseto.v4_public_sign(kp.secret_key, claims.to_json_str(), footer_json, b"ctx")?

let inspected = paseto.UntrustedToken.inspect(token)?
let rules = paseto.ClaimsValidationRules.new()
rules.validate_issuer_with("auth.example")

let (trusted, verified_claims) = paseto.v4_public_verify_claims(
    kp.public_key, inspected, rules, now + 30i64, .Some(footer_json), b"ctx",
)?
```

### PASERK Key Serialization & IDs

```blood
let sk = paseto.SymmetricKey.v4(raw32)?
let serialized: str = sk.to_paserk()            // "k4.local...."
let parsed = paseto.SymmetricKey.from_paserk(.V4, serialized)?
let lid = paseto.PaserkId.from_symmetric(sk)?   // "k4.lid...."
```

## Parity vs Upstream (`pasetors 0.9.1`)

| Feature Area | `pasetors 0.9.1` | `paseto` (Blood) | Notes |
|---|---|---|---|
| PASETO `v4.local` | Encrypt / Decrypt | Full (`v4_local_encrypt_with_nonce`, `v4_local_encrypt_into`, `v4_local_decrypt`, `v4_local_decrypt_into`) | Passes all official `4-E-1`..`4-E-10` & `4-F-1`..`4-F-5` vectors |
| PASETO `v4.public` | Sign / Verify | Full (`v4_public_sign`, `v4_public_verify`) | Passes all official `4-S-1`..`4-S-3` & `4-F-*` vectors |
| PASETO `v2.local` | Encrypt / Decrypt | Full (`v2_local_encrypt_with_nonce`, `v2_local_decrypt`) | BLAKE2b-192 nonce derivation + XChaCha20-Poly1305; passes `2-E-1`..`2-E-9` |
| PASETO `v2.public` | Sign / Verify | Full (`v2_public_sign`, `v2_public_verify`) | Passes all official `2-S-1`..`2-S-3` & `2-F-*` vectors |
| PAE (LE64 framing) | `pae::pae` | Full (`pae`, `pae3/4/5_into`, streaming `pae5_blake2b_mac_into`) | Zero-alloc streaming MAC for `v4.local` |
| Base64url no-pad | `ct-codecs` | Strict RFC 4648 §5 via `std.enc.Base64.UrlNoPad` | Rejects `=`, whitespace, and non-canonical trailing bits |
| PASERK (`k4.*`, `k2.*`) | `local`/`public`/`secret` + `lid`/`pid`/`sid` | Full parity for `k4.*` and `k2.*` | Passes all official `k4.*` & `k2.*` test vectors |
| `UntrustedToken` | Typed `UntrustedToken<T, V>` | Typed `parse_*` + auto-detect `inspect` | Extracts version, purpose, payload, and footer prior to verification |
| `Claims` & `ClaimsValidationRules` | `serde_json` + `time` | Full (`Claims`, `ClaimsValidationRules`, strict RFC 3339, unique JSON keys, depth ≤ 128) | Explicit `now_unix_secs: i64` keeps `caps: []` |
| `Footer` | `Footer` + regex key guard | Full (`max_keys`, `max_len`, `kid`, disallowed PASERK prefix guard) | Preserves JSON key insertion order |
| PASETO v3 / v5 / v6 | Optional features | Out of scope for v0.1.0 | P-384 (`v3`) and post-quantum/draft (`v5`/`v6`) deferred to future releases |
| Implicit OS CSPRNG | `getrandom` | Caller-supplied nonce / seed | Keeps core library 100% `caps: []` and deterministic |

## Known Limitations

- **Versions v3, v5, and v6:** Not included in `v0.1.0` (NIST P-384 ECDSA and draft post-quantum versions are deferred).
- **Caller-supplied entropy:** To preserve `caps: []` purity and freestanding `wasm32-unknown-unknown` compatibility, callers provide the 32-byte (`v4.local`) or 24-byte (`v2.local`) CSPRNG nonce and 32-byte Ed25519 seed explicitly.
- **Explicit UTC timestamp:** `Claims.new_at` and `ClaimsValidationRules.validate_claims` take `now_unix_secs: i64` explicitly rather than reading an OS clock.
- **All-zero Ed25519 seed:** Matches `pasetors 0.9.1` (`ed25519-compact`) by rejecting an all-zero 32-byte Ed25519 secret seed in `AsymmetricSecretKey`.

## Verification

```sh
export BLOOD_DB=/tmp/blood-paseto-db
export BLOOD_PKG_CACHE=/tmp/blood-paseto-pkg-cache
blood check
blood lint
blood test --engine vm
```

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the **MIT License** (see [LICENSE](LICENSE)).
See [NOTICE.md](NOTICE.md) for upstream `brycx/pasetors 0.9.1` and official PASETO/PASERK test vector attributions.
