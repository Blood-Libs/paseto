# Changelog

All notable changes to `paseto` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- Pure Blood (`v0.0.26`) PASETO v4 (`v4.local` and `v4.public`) token
  encryption, decryption, signing, and verification with optional footer and
  implicit assertion support.
- PASETO v2 (`v2.local` and `v2.public`) token encryption (with BLAKE2b-192
  nonce derivation and XChaCha20-Poly1305 AEAD), decryption, signing, and
  verification.
- Self-contained HChaCha20, XChaCha20, and XChaCha20-Poly1305 built on Blood
  `std.crypto` SIMD BLAKE2b, ChaCha20-Poly1305, Ed25519, constant-time compare,
  and strict RFC 4648 base64url (no padding).
- Pre-Authentication Encoding (`pae`, `pae3_into`, `pae4_into`, `pae5_into`,
  zero-alloc streaming `pae5_blake2b_mac_into`, `le64`).
- PASERK key serialization and BLAKE2b-264 key identifiers (`k4.local`,
  `k4.public`, `k4.secret`, `k4.lid`, `k4.pid`, `k4.sid`, plus `k2.*`).
- Structured `Claims`, `ClaimsValidationRules` (with explicit `now_unix_secs: i64`
  and strict PASETO RFC 3339 datetime parsing/formatting), `Footer` (with
  `max_keys`, `max_len`, unique JSON key checks at all depths, and disallowed
  PASERK prefix guards), and `UntrustedToken.inspect`.
- Official PASETO v4, PASETO v2, PASERK, HChaCha20, and PAE test vectors,
  `@budget(max_heap_allocs: 0)` zero-allocation proofs, and `std.Tape`
  property/fuzz test suites (`23` tests, `0` lint findings).
