# Sodium

`selenite.sodium` exposes a small, safe libsodium subset to Lua for random bytes, hashing, HMAC, Ed25519 signatures, secret-key encryption, public-key encryption, and AEAD.\
Crypto is never hand-rolled, and every function is a thin, size-checked wrapper over libsodium.

## Build gating

`selenite.sodium` compiles when `SELENITE_ENABLE_SODIUM` is on, which defaults to `ON` and disables with a warning when libsodium is missing.\
When disabled, `selenite.sodium` is absent rather than a call-time stub.\
Set a prefix with `SELENITE_SODIUM_ROOT` if needed, see [Getting Started](Getting-Started).

AES-256-GCM and AEGIS-256 are runtime-gated and return `nil, { code = "unsupported" }` when libsodium or CPU cannot provide them, while Chacha20-Poly1305 and XChacha20-Poly1305 are always available when built.

## Values and sizes

- All binary values are Lua strings, and keys, nonces, ciphertext, and signatures are raw bytes.
- Use `selenite.codecs.hex` or `selenite.codecs.base64` for text forms.
- A wrong key, nonce, or output length returns `nil` plus an error table with `code = "invalid_argument"`.
- Binary input is validated by exact length before any operation.

Common sizes:

| Item | Bytes |
| --- | --- |
| secretbox key | 32 |
| secretbox nonce | 24 |
| box public key | 32 |
| box secret key | 32 |
| box nonce | 24 |
| Ed25519 public key | 32 |
| detached signature | 64 |

AEAD namespaces use their own key and nonce sizes, and `nonce()` returns the correct size.

## Random bytes

```text
selenite.sodium.randombytes(size) -> string, err
```

`size` is a positive integer up to 16 MiB, and the function returns exactly `size` random bytes.

## Hash

```text
selenite.sodium.hash.blake2b(message [, outlen]) -> string, err
selenite.sodium.hash.sha256(message) -> string, err
selenite.sodium.hash.sha512(message) -> string, err
```

`blake2b` defaults to 32 output bytes with `outlen` from 16 to 64, `sha256` returns 32 bytes, and `sha512` returns 64 bytes.

## HMAC

```text
selenite.sodium.hmac.key256() -> key
selenite.sodium.hmac.sha256(message, key) -> string, err
selenite.sodium.hmac.key512() -> key
selenite.sodium.hmac.sha512(message, key) -> string, err
selenite.sodium.hmac.key512256() -> key
selenite.sodium.hmac.sha512256(message, key) -> string, err
```

The `key*` helpers generate a matching HMAC key, and the `sha*` helpers return the authentication code as bytes.

## Signatures

```text
selenite.sodium.sign.keypair() -> public, secret
selenite.sodium.sign.sign(message, secret) -> signature, err
selenite.sodium.sign.verify(message, signature, public) -> boolean, err
```

- `keypair` returns an Ed25519 public key and secret key, and `sign` returns a detached 64-byte signature.
- `verify` returns `true` for a valid signature and `false` for a mismatch, while a wrong-size signature or key returns `false` plus an error table with code `invalid_argument`.

## Secretbox

```text
selenite.sodium.secretbox.keygen() -> key
selenite.sodium.secretbox.nonce() -> nonce
selenite.sodium.secretbox.encrypt(message, key, nonce) -> ciphertext, err
selenite.sodium.secretbox.decrypt(ciphertext, key, nonce) -> message, err
selenite.sodium.secretbox.encode(message, key) -> ciphertext_with_nonce, err
selenite.sodium.secretbox.decode(ciphertext_with_nonce, key) -> message, err
```

- `encrypt` returns ciphertext with the authentication tag, and `decrypt` returns plaintext or `nil, { code = "crypto_error" }` when authentication fails.
- `encode` generates a random nonce and prepends it, and `decode` reads that nonce prefix.

## Box

```text
selenite.sodium.box.keypair() -> public, secret
selenite.sodium.box.nonce() -> nonce
selenite.sodium.box.encrypt(message, nonce, peer_public, secret) -> ciphertext, err
selenite.sodium.box.decrypt(ciphertext, nonce, peer_public, secret) -> message, err
selenite.sodium.box.encode(message, peer_public, secret) -> ciphertext_with_nonce, err
selenite.sodium.box.decode(ciphertext_with_nonce, peer_public, secret) -> message, err
```

`box` is the public-key equivalent of `secretbox`, `encode` generates and prepends the nonce, and `decode` reads it.

## AEAD

AEAD helpers live under `selenite.sodium.aead`:

| Namespace | Alias |
| --- | --- |
| `chacha20poly1305` | `chachapoly` |
| `xchacha20poly1305` | `xchachapoly` |
| `aes256gcm` | `gcm` |
| `aegis256` | `aegis` |

Each namespace provides:

```text
nonce() -> nonce
key([base [, salt]]) -> key, err
encrypt(message, key, nonce) -> ciphertext, err
decrypt(ciphertext, key, nonce) -> message, err
encode(message, key) -> ciphertext_with_nonce, err
decode(ciphertext_with_nonce, key) -> message, err
```

- `key()` generates a random key, while `base` with optional `salt` derives by hashing salt and base with BLAKE2b rather than a password KDF.
- `encode` generates and prepends a random nonce, `decode` reads it, and no AEAD call accepts associated data.
- AES-256-GCM and AEGIS-256 return `nil, { code = "unsupported" }` when unavailable.

## Example

```lua
local key = selenite.sodium.secretbox.keygen()
local nonce = selenite.sodium.secretbox.nonce()
local sealed, err = selenite.sodium.secretbox.encrypt("hello", key, nonce)
if err then
    print(err.code, err.message)
    return
end
print(selenite.sodium.secretbox.decrypt(sealed, key, nonce))
```

The combined helpers generate and prepend a nonce:

```lua
local key = selenite.sodium.secretbox.keygen()
local sealed = selenite.sodium.secretbox.encode("hello", key)
local plain = selenite.sodium.secretbox.decode(sealed, key)
print(plain)
```

## Errors

| Code | Meaning |
| --- | --- |
| `invalid_argument` | Wrong key, nonce, signature, or output length |
| `crypto_error` | Authentication failure on decrypt or decode |
| `unsupported` | Algorithm unavailable in this libsodium or CPU |
| `internal` | libsodium initialization or allocation failure |

Errors carry `module = "sodium"`.\
No handle is involved because these functions are synchronous and stateless.

## Security notes

- Never reuse a nonce with the same key for `secretbox`, `box`, or AEAD, because reuse breaks confidentiality and authenticity while `encode` and `decode` prepend a fresh nonce.
- Secret keys and plaintext in Lua strings cannot be wiped by the binding.
  - Lua strings are immutable and may be interned, and the embedding application owns key lifetime and memory hygiene.
- The binding validates sizes and maps errors but is not a security audit, and constant-time behavior comes from libsodium.
- `pwhash` Argon2, key derivation beyond AEAD `key(base, salt)`, and streaming APIs are not exposed.

## Threading

All sodium functions are synchronous on the owner thread, and large inputs are not offloaded.

## See also

- [Runtime](Runtime) for the owner-thread callback model.
- [Codecs](Codecs) for hex and base64 conversion.
- [Getting Started](Getting-Started) for the libsodium build option.
