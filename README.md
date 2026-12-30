# blood-ripemd160

RIPEMD-160 in pure Blood, plus `hash160` — the SHA-256-then-RIPEMD-160 hash that Bitcoin,
Litecoin, Dogecoin and Triangles use for legacy (P2PKH) address payloads.

Blood's `std.crypto` ships SHA-256, SHA-512, Keccak-256, BLAKE3, HMAC, PBKDF2, HKDF, ed25519 and
AES-GCM, but no RIPEMD-160, and the first-party package catalog has no package for it either. That
leaves the P2PKH address path with no way to compute its hash. This package fills that gap with no
`needs` and no `ffi`.

## Install

```sh
blood pkg add github:SamiAhmed7777/blood_ripemd160@v0.1.0
```

## API

```blood
blood_ripemd160.digest(data: [u8]) -> [u8; 20]
blood_ripemd160.hash160(data: [u8]) -> [u8; 20]   // RIPEMD-160(SHA-256(data))
blood_ripemd160.rol(x: u32, n: u32) -> u32

pub const DIGEST_LEN: u64   // 20
```

`digest` is one-shot over a slice. The compression function is table-driven: the four 80-entry
round tables and the round constants are transcribed mechanically from Bitcoin Core's
`src/crypto/blood_ripemd160.cpp`.

## Tests

```sh
blood test    # 5 passed, 0 failed
blood check   # ok
blood lint    # 0 findings
```

- The RFC 2286 vectors (empty input, `a`, `abc`, `message digest`, the alphabet, the 56-byte
  two-block message, the alphanumeric string, `1234567890` eight times) plus one million `a`s —
  each cross-computed here with OpenSSL's RIPEMD-160 through Python's `hashlib`.
- `hash160` anchored on the Bitcoin genesis coinbase public key: its `hash160` is
  `62e907b15cbf27d5425399ebf6f0fb50ebb88f18`, which is the payload of
  `1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa`.
- Multi-block absorption (100-byte input) and a one-byte-change avalanche check.

## Limits

- Pre-alpha, unaudited, not for production. No constant-time claims; RIPEMD-160 here is for
  public hash commitments, not for hiding secrets.
- One-shot API only: no streaming/incremental hasher, no HMAC-RIPEMD-160.
- RIPEMD-160 is only 160 bits and is deprecated for new designs; it is implemented because
  existing UTXO chains' address formats require it.

## Related

- [blood-base58](https://github.com/SamiAhmed7777/blood_base58) — `encode_check(hash160(pubkey))`
  is a legacy address
- [blood-spv](https://github.com/SamiAhmed7777/blood_spv) — header and merkle proof verification

MIT licensed.
