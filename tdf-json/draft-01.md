# TDF-JSON Specification

**Version:** draft-01
**Status:** Draft
**Date:** December 2026
**Obsoletes:** draft-00

## Abstract

TDF-JSON defines a JSON-based container format for the Trusted Data Format (TDF) that embeds encrypted payloads inline rather than using a ZIP archive. This format is optimized for JSON-RPC protocols, REST APIs, Agent-to-Agent (A2A) communication, and Model Context Protocol (MCP) integrations where JSON is the native transport.

## 1. Introduction

### 1.1 Background

The standard OpenTDF format packages a `manifest.json` file and encrypted payload within a ZIP archive. While effective for file-based workflows, this approach introduces overhead in environments where JSON is the native data format:

- ZIP encoding/decoding overhead
- Base64 encoding of entire ZIP for JSON transport
- Complexity in streaming scenarios
- Impedance mismatch with JSON-RPC and REST APIs

### 1.2 Goals

TDF-JSON addresses these challenges by:

1. Eliminating ZIP container overhead
2. Providing a single JSON document containing both manifest and payload
3. Maintaining full compatibility with OpenTDF semantics and security properties
4. Enabling seamless embedding in JSON-RPC messages and API responses
5. Supporting streaming scenarios through chunked payload encoding

### 1.3 Relationship to OpenTDF

TDF-JSON is a **container format** that uses the same cryptographic primitives, key access mechanisms, policy structures, and KAS protocols as OpenTDF. The manifest schema is extended to support inline payloads while remaining backwards-compatible with existing tooling.

## 2. Specification

### 2.1 Document Structure

A TDF-JSON document is a single JSON object with the following top-level structure:

```json
{
  "tdf": "json",
  "version": "1.0.0",
  "created": "2026-01-17T12:00:00Z",
  "manifest": { ... },
  "payload": { ... }
}
```

### 2.2 Top-Level Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `tdf` | string | Yes | MUST be `"json"` to identify this as a TDF-JSON document |
| `version` | string | Yes | Semantic version of this specification (e.g., `"1.0.0"`) |
| `created` | string | No | ISO 8601 timestamp of document creation |
| `manifest` | object | Yes | The TDF manifest containing encryption and policy information |
| `payload` | object | Yes | The inline encrypted payload container |

### 2.3 Manifest Object

The manifest object follows the OpenTDF manifest schema with the following structure:

```json
{
  "manifest": {
    "encryptionInformation": {
      "type": "split",
      "keyAccess": [ ... ],
      "method": { ... },
      "integrityInformation": { ... },
      "policy": "base64_encoded_policy"
    },
    "assertions": [ ... ]
  }
}
```

#### 2.3.1 encryptionInformation

The `encryptionInformation` object is identical to OpenTDF specification:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | Yes | Key split type. MUST be `"split"` |
| `keyAccess` | array | Yes | Array of Key Access Objects |
| `method` | object | Yes | Encryption method details |
| `integrityInformation` | object | Yes | Payload integrity information |
| `policy` | string | Yes | Base64-encoded policy object |

#### 2.3.2 keyAccess Array

Each Key Access Object follows the OpenTDF schema:

```json
{
  "type": "mlkem-wrapped",
  "url": "https://kas.example.com/api/kas",
  "protocol": "kas",
  "wrappedKey": "base64_der_mlkem_envelope",
  "policyBinding": {
    "alg": "HS256",
    "hash": "base64_policy_binding_hash"
  },
  "schemaVersion": "1.0",
  "encryptedMetadata": "base64_encrypted_metadata",
  "kid": "key_identifier"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | Yes | One of `"mlkem-wrapped"`, `"wrapped"` or `"remote"`. Writers MUST use `"mlkem-wrapped"` for new content (Section 3.3.2). `"wrapped"` is read-only for content created before draft-01 |
| `url` | string | Yes | KAS endpoint URL |
| `protocol` | string | Yes | Protocol identifier (typically `"kas"`) |
| `wrappedKey` | string | Yes | Base64-encoded wrapped symmetric key. For `"mlkem-wrapped"`, the DER envelope of Section 3.3.2 |
| `policyBinding` | object | Yes | Cryptographic binding of key to policy |
| `ephemeralPublicKey` | string | Conditional | Base64-encoded compressed SEC1 point. REQUIRED for legacy EC key wrapping (Section 3.3.1). MUST be absent for `"mlkem-wrapped"` |
| `schemaVersion` | string | No | Schema version (e.g., `"1.0"`) |
| `encryptedMetadata` | string | No | Base64-encoded encrypted metadata |
| `kid` | string | No | Key identifier for key lookup |

#### 2.3.3 method Object

```json
{
  "algorithm": "AES-256-GCM",
  "iv": "base64_initialization_vector",
  "isStreamable": true
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `algorithm` | string | Yes | Encryption algorithm. MUST be `"AES-256-GCM"` |
| `iv` | string | Yes | Base64-encoded initialization vector |
| `isStreamable` | boolean | No | Whether payload supports streaming decryption |

#### 2.3.4 integrityInformation Object

```json
{
  "rootSignature": {
    "alg": "HS256",
    "sig": "base64_root_signature"
  },
  "segmentHashAlg": "GMAC",
  "segments": [ ... ],
  "segmentSizeDefault": 1048576,
  "encryptedSegmentSizeDefault": 1048604
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `rootSignature` | object | Yes | Root signature over all segments |
| `segmentHashAlg` | string | Yes | Hash algorithm for segments (`"GMAC"` or `"SHA256"`) |
| `segments` | array | No | Array of segment hash objects (for large payloads) |
| `segmentSizeDefault` | integer | No | Default segment size in bytes |
| `encryptedSegmentSizeDefault` | integer | No | Default encrypted segment size |

#### 2.3.5 assertions Array (Optional)

Assertions provide cryptographically verifiable statements about the TDF:

```json
{
  "id": "assertion_uuid",
  "type": "handling",
  "scope": "tdo",
  "appliesToState": "encrypted",
  "statement": { ... },
  "binding": {
    "method": "jws",
    "signature": "base64_signature"
  }
}
```

### 2.4 Payload Object

The payload object contains the encrypted data inline:

```json
{
  "payload": {
    "type": "inline",
    "protocol": "base64",
    "mimeType": "application/octet-stream",
    "isEncrypted": true,
    "length": 1234,
    "value": "base64_encoded_ciphertext"
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | Yes | MUST be `"inline"` for TDF-JSON |
| `protocol` | string | Yes | Encoding protocol. MUST be `"base64"` |
| `mimeType` | string | No | MIME type of the plaintext content |
| `isEncrypted` | boolean | Yes | MUST be `true` |
| `length` | integer | No | Length of ciphertext in bytes (before base64) |
| `value` | string | Yes | Base64-encoded ciphertext |

#### 2.4.1 Chunked Payload (Optional)

For large payloads or streaming scenarios, the payload may use chunked encoding:

```json
{
  "payload": {
    "type": "inline",
    "protocol": "base64-chunked",
    "mimeType": "application/octet-stream",
    "isEncrypted": true,
    "chunks": [
      {
        "index": 0,
        "value": "base64_chunk_0",
        "hash": "base64_gmac_tag"
      },
      {
        "index": 1,
        "value": "base64_chunk_1",
        "hash": "base64_gmac_tag"
      }
    ]
  }
}
```

## 3. Cryptographic Operations

### 3.1 Encryption

TDF-JSON uses the same encryption process as OpenTDF:

1. Generate a random 256-bit symmetric key (payload key)
2. Generate a random 96-bit (12-byte) IV
3. Encrypt plaintext using AES-256-GCM with the payload key and IV
4. The ciphertext includes the GCM authentication tag
5. Wrap the payload key to the KAS ML-KEM-1024 public key (Section 3.3.2). Writers MUST NOT create new RSA or EC wraps
6. Compute policy binding: `HMAC-SHA256(wrappedKey, SHA256(policy))`

### 3.2 Decryption

1. Parse the TDF-JSON document
2. Request key unwrap from KAS (providing wrapped key and policy binding)
3. KAS validates policy and returns unwrapped payload key
4. Decrypt ciphertext using AES-256-GCM with payload key and IV
5. Verify integrity using rootSignature and segment hashes

### 3.3 Key Wrapping Algorithms

| Algorithm | Key Type | `type` | Status |
|-----------|----------|--------|--------|
| `mlkem:1024` | ML-KEM-1024 (FIPS 203) | `"mlkem-wrapped"` | REQUIRED for new content (Section 3.3.2) |
| `RSA-OAEP` | RSA-2048+ | `"wrapped"` | Legacy. Readers MAY accept; writers MUST NOT create |
| `ec:secp256r1` | P-256 | `"wrapped"` | Legacy (Section 3.3.1). Readers MAY accept; writers MUST NOT create |
| `ec:secp384r1` | P-384 | `"wrapped"` | Legacy (Section 3.3.1). Readers MAY accept; writers MUST NOT create |
| `ec:secp521r1` | P-521 | `"wrapped"` | Legacy (Section 3.3.1). Readers MAY accept; writers MUST NOT create |

draft-01 targets CNSA 2.0: ML-KEM-1024 for key establishment, AES-256 for content. RSA and elliptic-curve wraps can be broken by a cryptographically relevant quantum computer, so a payload key wrapped that way today can be recovered later by anyone who stored the TDF. Content created before draft-01 keeps its wrap; there is no requirement to re-wrap it.

`mlkem:768` exists in the OpenTDF platform but is below CNSA 2.0. Writers MUST NOT use it; readers MAY accept it.

#### 3.3.1 EC Key Wrapping (ECIES)

When using elliptic curve key wrapping, implementations MUST use compressed SEC1 point encoding for the ephemeral public key. The process is:

**Encryption (Key Wrap):**

1. Generate an ephemeral EC key pair on the same curve as the KAS public key
2. Compute shared secret using ECDH: `Z = ECDH(ephemeral_private, kas_public)`
3. Derive wrapping key using HKDF-SHA256:
   - Input: `Z` (shared secret)
   - Salt: empty
   - Info: `"OpenTDF"` (7 bytes)
   - Output: 32 bytes (256-bit AES key)
4. Generate random 12-byte nonce
5. Encrypt payload key using AES-256-GCM with derived key and nonce
6. Encode ephemeral public key as **compressed SEC1 point** (see below)
7. Store in keyAccess:
   - `wrappedKey`: Base64(`nonce[12] || ciphertext || tag[16]`)
   - `ephemeralPublicKey`: Base64(compressed SEC1 point)

**Compressed SEC1 Point Format:**

Ephemeral public keys MUST be encoded as compressed SEC1 points:

| Curve | Compressed Size | Base64 Length |
|-------|-----------------|---------------|
| P-256 (secp256r1) | 33 bytes | 44 characters |
| P-384 (secp384r1) | 49 bytes | 68 characters |
| P-521 (secp521r1) | 67 bytes | 92 characters |

The compressed format uses a single prefix byte (`0x02` or `0x03`) followed by the x-coordinate. This provides ~50% size savings compared to uncompressed points (65, 97, or 133 bytes respectively).

**Decryption (Key Unwrap):**

1. Decode `ephemeralPublicKey` from Base64 to compressed SEC1 bytes
2. Parse compressed SEC1 point to recover full public key
3. Compute shared secret: `Z = ECDH(kas_private, ephemeral_public)`
4. Derive wrapping key using HKDF-SHA256 (same parameters as encryption)
5. Decode `wrappedKey` from Base64 to get `nonce || ciphertext || tag`
6. Decrypt using AES-256-GCM to recover payload key

**Example keyAccess for legacy EC wrapping:**

```json
{
  "type": "wrapped",
  "url": "https://kas.example.com",
  "protocol": "kas",
  "wrappedKey": "kfZnDPX0nx7+9XbrZTtZQWDi1IWf2PPQ5zNBupV8wOysf9bysl7eFWWxEeQJrIjCuDjDZB7uVMhCeztb",
  "policyBinding": {
    "alg": "HS256",
    "hash": "XjRqMmzbGGSbNWzfctgZh8mZwH7X2uE0ta9FRL13bfI="
  },
  "ephemeralPublicKey": "A2EIdYZrPnUWFOr+d/HK97GafiBwwOqb3FqwGZxJUmPa",
  "schemaVersion": "1.0"
}
```

Note: The `ephemeralPublicKey` value `"A2EIdYZrPnUWFOr+d/HK97GafiBwwOqb3FqwGZxJUmPa"` decodes to 33 bytes starting with `0x03`, indicating a compressed P-256 point.

#### 3.3.2 ML-KEM-1024 Key Wrapping

This is the OpenTDF platform's `mlkem-wrapped` key access with the `mlkem:1024` KAS key type. It wraps the payload key directly with the ML-KEM shared secret, with no key derivation step, so that a KAS whose private key lives in an HSM or a cloud KMS can unwrap it.

**KAS public key.** An ML-KEM-1024 encapsulation key (1,568 bytes), published as a PEM `PUBLIC KEY` block holding an X.509 SubjectPublicKeyInfo with algorithm OID `2.16.840.1.101.3.4.4.3` (id-alg-ml-kem-1024) and no parameters. The KAS advertises its algorithm as `mlkem:1024`.

**Encryption (Key Wrap):**

1. `(K, c) = ML-KEM-1024.Encaps(ek)`, where `ek` is the KAS encapsulation key. `K` is 32 bytes and `c` is 1,568 bytes.
2. Generate a random 12-byte nonce.
3. `E = nonce || AES-256-GCM-Encrypt(key = K, nonce, aad = empty, plaintext = payload key)`, with the 16-byte tag appended.
4. Encode the envelope in DER:

   ```asn1
   MLKEMWrappedKey ::= SEQUENCE {
       mlkemCiphertext  [0] IMPLICIT OCTET STRING,  -- c, 1,568 bytes
       encryptedDEK     [1] IMPLICIT OCTET STRING   -- E
   }
   ```

5. Store in keyAccess:
   - `type`: `"mlkem-wrapped"`
   - `wrappedKey`: Base64(DER envelope)
   - `kid`: the KAS key identifier
   - `ephemeralPublicKey`: absent

`K` is used as the AES-256 key as it is. FIPS 203 defines it as a uniformly random 32-byte value that is fresh for every encapsulation, so a KDF adds nothing, and the `mlkem-wrapped` type itself separates this use from any other. Implementations MUST NOT apply HKDF or any other KDF to `K`; doing so produces envelopes no other implementation can open.

For a 32-byte payload key the envelope is 1,638 bytes (2,184 Base64 characters).

**Decryption (Key Unwrap), at the KAS:**

1. Decode `wrappedKey` from Base64 and parse the DER envelope. Reject trailing bytes, and reject a `mlkemCiphertext` that is not exactly 1,568 bytes.
2. `K = ML-KEM-1024.Decaps(dk, c)`.
3. Split `encryptedDEK` into the 12-byte nonce and the ciphertext with tag, and open it with AES-256-GCM under `K`.
4. If the tag check fails, reject the key access object. ML-KEM's implicit rejection returns an unrelated `K` for a wrong key or a tampered ciphertext, so the tag check is what detects both.

Policy binding is unchanged: `HMAC-SHA256` keyed with the payload key over the Base64 policy string.

**Private key storage** is up to the KAS. A central KAS SHOULD keep its decapsulation key in an HSM or KMS that performs `Decaps` and returns `K` (for example AWS KMS `Decapsulate`). A KAS that runs offline on a device keeps the key on that device. Where a private key is exchanged between implementations, the OpenTDF platform's form is a PKCS#8 (RFC 5958) `PRIVATE KEY` holding the 64-byte seed `d || z`.

### 3.4 Rewrap with an ML-KEM-1024 Session Key

The KAS returns a payload key to the client wrapped to a client session key. For `"mlkem-wrapped"` key access the session key MUST be ML-KEM-1024 as well, or the quantum-safe wrap at rest is undone by a classical wrap in transit.

1. The client generates a fresh ML-KEM-1024 key pair for each rewrap request and sends the encapsulation key as `clientPublicKey`, a PEM SubjectPublicKeyInfo as in Section 3.3.2.
2. The KAS unwraps the payload key (Section 3.3.2), evaluates policy, and wraps the payload key to `clientPublicKey` with the same envelope and steps as Section 3.3.2.
3. The KAS returns the Base64 DER envelope as `entityWrappedKey`. `sessionPublicKey` is empty, since there is no KAS ephemeral key.
4. The client decapsulates with its session decapsulation key, opens the envelope, and discards the session key.

A KAS MUST NOT return the payload key of an `"mlkem-wrapped"` key access object under an RSA or EC `clientPublicKey`. A KAS MAY accept an ML-KEM-1024 `clientPublicKey` for legacy `"wrapped"` objects.

## 4. MIME Type and File Extension

| Property | Value |
|----------|-------|
| MIME Type | `application/tdf+json` |
| File Extension | `.tdf.json` or `.tdfjson` |

## 5. Complete Example

```json
{
  "tdf": "json",
  "version": "1.0.0",
  "created": "2026-01-17T12:00:00Z",
  "manifest": {
    "encryptionInformation": {
      "type": "split",
      "keyAccess": [
        {
          "type": "wrapped",
          "url": "https://kas.example.com/api/kas",
          "protocol": "kas",
          "wrappedKey": "M7GGpjpTsSNclmmW9Oa94N9Qy/+QI9iTWXdUgmFT1NWClIZrKEl/Au13nVBDg+P9KympzVZgpHQv8JA1T8GckkFmGbVwc/fFW9OA90aJc0dsUo5ezewgrvd6DOWUskexoxK1o8Xag/fBoLReK3iysvEcPbwTwvhvVEpuS6CpsriQ3hW/PXmGysera/YkRyYMT395ty2MAnfvQJnEssw21l0cpDC7CDU7cR0KCFEvZKW4UBy/zC73JZZk7GoRCbkXBaoyX6snzg22eXy9pG+s+R+X7SEkUduqfxYY7EQkEoOFK7aroqmGcsDaxUQaZYiLY3cwSFCOPtkQJL6X4cB1xA==",
          "policyBinding": {
            "alg": "HS256",
            "hash": "MzA0NGFjM2ViYzliYWU1ODg4Yjg2MDM1ZWZiZTIzYjJlN2U4Y2YyZTdjOWEwMjZlZDg1YTQwYjg0YTk4NzFjZg=="
          },
          "encryptedMetadata": "eyJjaXBoZXJ0ZXh0IjoiRDlGM0VIeTB4dXkwQU80OFBZTXc3UkI5Y3FTeC9ZVHdwcTZtR1M1cyIsIml2IjoiRDlGM0VIeTB4dXkwQU80OCJ9"
        }
      ],
      "method": {
        "algorithm": "AES-256-GCM",
        "iv": "D9F3EHy0xuy0AO48",
        "isStreamable": true
      },
      "integrityInformation": {
        "rootSignature": {
          "alg": "HS256",
          "sig": "ZmNjOTc4Y2VkZWM3Yjg4NWQ4MTkzMzg0NTU2N2M3YWUxMGUyOWUxYWFjNWFiNDY3NzNiZmNmNjJhOTI3N2FmOA=="
        },
        "segmentHashAlg": "GMAC",
        "segments": [],
        "segmentSizeDefault": 1048576,
        "encryptedSegmentSizeDefault": 1048604
      },
      "policy": "eyJ1dWlkIjoiYjU4ZmY0ZDQtNjc2OC00ODRlLWJjMzEtMjEwYjU0YmYxY2I4IiwiYm9keSI6eyJkYXRhQXR0cmlidXRlcyI6W10sImRpc3NlbSI6W119fQ=="
    }
  },
  "payload": {
    "type": "inline",
    "protocol": "base64",
    "mimeType": "text/plain",
    "isEncrypted": true,
    "value": "nF0zMXcMmkU4hmSugL2/KQz8BUUosMY0PDEioTp0lnZGM+epTZsB"
  }
}
```

## 6. Security Considerations

### 6.1 Inherited Security Properties

TDF-JSON inherits all security properties from OpenTDF:

- **Confidentiality**: AES-256-GCM encryption with authenticated encryption
- **Integrity**: GMAC tags and root signatures
- **Access Control**: Attribute-based access control (ABAC) via policy
- **Key Protection**: Keys wrapped and managed by KAS
- **Policy Binding**: Cryptographic binding prevents policy tampering

### 6.2 JSON-Specific Considerations

1. **Size Overhead**: Base64 encoding adds ~33% size overhead compared to binary payload
2. **Memory**: Large payloads require full document parsing; use chunked encoding for streaming
3. **Character Encoding**: Documents MUST use UTF-8 encoding
4. **Whitespace**: Whitespace in JSON is not significant for parsing but affects size

### 6.3 Transport Security

- TDF-JSON documents SHOULD be transmitted over TLS 1.3+ with a post-quantum key exchange (ML-KEM-1024 where both ends support it)
- Documents MAY be signed at the transport layer for additional authenticity
- Cache-Control headers SHOULD prevent caching of encrypted content

## 7. Interoperability

### 7.1 Conversion to/from OpenTDF

TDF-JSON documents can be converted to standard OpenTDF (ZIP) format:

1. Extract `manifest` object, serialize as `manifest.json`
2. Decode payload `value` from base64, write as `0.payload`
3. Update manifest `payload.type` to `"reference"` and `payload.url` to `"0.payload"`
4. Package into ZIP archive

### 7.2 JSON-RPC Integration

TDF-JSON is designed for embedding in JSON-RPC messages:

```json
{
  "jsonrpc": "2.0",
  "method": "sendSecureMessage",
  "params": {
    "recipient": "user@example.com",
    "content": {
      "tdf": "json",
      "version": "1.0.0",
      "manifest": { ... },
      "payload": { ... }
    }
  },
  "id": 1
}
```

### 7.3 MCP Integration

For Model Context Protocol, TDF-JSON enables secure context sharing:

```json
{
  "context": {
    "type": "encrypted",
    "format": "tdf-json",
    "data": {
      "tdf": "json",
      "version": "1.0.0",
      "manifest": { ... },
      "payload": { ... }
    }
  }
}
```

## 8. References

- [OpenTDF Specification](https://opentdf.io/spec)
- [RFC 8259 - JSON](https://datatracker.ietf.org/doc/html/rfc8259)
- [RFC 5116 - AES-GCM](https://datatracker.ietf.org/doc/html/rfc5116)
- [RFC 4648 - Base64](https://datatracker.ietf.org/doc/html/rfc4648)
- [FIPS 203 - ML-KEM](https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.203.pdf)
- [draft-ietf-lamps-kyber-certificates - ML-KEM in X.509 SubjectPublicKeyInfo](https://datatracker.ietf.org/doc/draft-ietf-lamps-kyber-certificates/)
- [OpenTDF platform ADR 2026-06-16: ML-KEM direct key wrap](https://github.com/opentdf/platform/blob/main/adr/decisions/2026-06-16-mlkem-direct-key-wrap.md)
- NSA, Commercial National Security Algorithm Suite 2.0 (CNSA 2.0)

## Appendix A: JSON Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://opentdf.io/schemas/tdf-json/1.0.0",
  "title": "TDF-JSON",
  "type": "object",
  "required": ["tdf", "version", "manifest", "payload"],
  "properties": {
    "tdf": {
      "type": "string",
      "const": "json"
    },
    "version": {
      "type": "string",
      "pattern": "^\\d+\\.\\d+\\.\\d+$"
    },
    "created": {
      "type": "string",
      "format": "date-time"
    },
    "manifest": {
      "$ref": "#/$defs/manifest"
    },
    "payload": {
      "$ref": "#/$defs/payload"
    }
  },
  "$defs": {
    "manifest": {
      "type": "object",
      "required": ["encryptionInformation"],
      "properties": {
        "encryptionInformation": {
          "$ref": "#/$defs/encryptionInformation"
        },
        "assertions": {
          "type": "array",
          "items": {
            "$ref": "#/$defs/assertion"
          }
        }
      }
    },
    "encryptionInformation": {
      "type": "object",
      "required": ["type", "keyAccess", "method", "integrityInformation", "policy"],
      "properties": {
        "type": {
          "type": "string",
          "const": "split"
        },
        "keyAccess": {
          "type": "array",
          "minItems": 1,
          "items": {
            "$ref": "#/$defs/keyAccess"
          }
        },
        "method": {
          "$ref": "#/$defs/method"
        },
        "integrityInformation": {
          "$ref": "#/$defs/integrityInformation"
        },
        "policy": {
          "type": "string"
        }
      }
    },
    "keyAccess": {
      "type": "object",
      "required": ["type", "url", "protocol", "wrappedKey", "policyBinding"],
      "properties": {
        "type": {
          "type": "string",
          "enum": ["mlkem-wrapped", "wrapped", "remote"]
        },
        "url": {
          "type": "string",
          "format": "uri"
        },
        "protocol": {
          "type": "string"
        },
        "wrappedKey": {
          "type": "string"
        },
        "policyBinding": {
          "type": "object",
          "required": ["alg", "hash"],
          "properties": {
            "alg": {
              "type": "string"
            },
            "hash": {
              "type": "string"
            }
          }
        },
        "ephemeralPublicKey": {
          "type": "string",
          "description": "Base64-encoded compressed SEC1 point. Required for EC key wrapping. P-256: 33 bytes (44 chars), P-384: 49 bytes (68 chars), P-521: 67 bytes (92 chars)."
        },
        "schemaVersion": {
          "type": "string"
        },
        "encryptedMetadata": {
          "type": "string"
        },
        "kid": {
          "type": "string"
        }
      }
    },
    "method": {
      "type": "object",
      "required": ["algorithm", "iv"],
      "properties": {
        "algorithm": {
          "type": "string",
          "const": "AES-256-GCM"
        },
        "iv": {
          "type": "string"
        },
        "isStreamable": {
          "type": "boolean"
        }
      }
    },
    "integrityInformation": {
      "type": "object",
      "required": ["rootSignature", "segmentHashAlg"],
      "properties": {
        "rootSignature": {
          "type": "object",
          "required": ["alg", "sig"],
          "properties": {
            "alg": {
              "type": "string"
            },
            "sig": {
              "type": "string"
            }
          }
        },
        "segmentHashAlg": {
          "type": "string",
          "enum": ["GMAC", "SHA256"]
        },
        "segments": {
          "type": "array"
        },
        "segmentSizeDefault": {
          "type": "integer"
        },
        "encryptedSegmentSizeDefault": {
          "type": "integer"
        }
      }
    },
    "payload": {
      "type": "object",
      "required": ["type", "protocol", "isEncrypted", "value"],
      "properties": {
        "type": {
          "type": "string",
          "const": "inline"
        },
        "protocol": {
          "type": "string",
          "enum": ["base64", "base64-chunked"]
        },
        "mimeType": {
          "type": "string"
        },
        "isEncrypted": {
          "type": "boolean",
          "const": true
        },
        "length": {
          "type": "integer"
        },
        "value": {
          "type": "string"
        },
        "chunks": {
          "type": "array",
          "items": {
            "type": "object",
            "required": ["index", "value"],
            "properties": {
              "index": {
                "type": "integer"
              },
              "value": {
                "type": "string"
              },
              "hash": {
                "type": "string"
              }
            }
          }
        }
      }
    },
    "assertion": {
      "type": "object",
      "required": ["id", "type", "scope", "statement", "binding"],
      "properties": {
        "id": {
          "type": "string"
        },
        "type": {
          "type": "string"
        },
        "scope": {
          "type": "string"
        },
        "appliesToState": {
          "type": "string"
        },
        "statement": {
          "type": "object"
        },
        "binding": {
          "type": "object"
        }
      }
    }
  }
}
```

## Appendix B: Changelog

### draft-01 (December 2026)
- Added `"mlkem-wrapped"` key access with ML-KEM-1024 (Section 3.3.2), matching the OpenTDF platform's pure ML-KEM KAS keys and direct wrap
- New content MUST use ML-KEM-1024; RSA and EC wraps are read-only legacy
- Added ML-KEM-1024 rewrap session keys (Section 3.4)

### draft-00 (January 2026)
- Initial draft specification
- Added EC key wrapping (ECIES) with mandatory compressed SEC1 points
- Added `ephemeralPublicKey` field to keyAccess for EC wrapping
- Added `schemaVersion` field to keyAccess
