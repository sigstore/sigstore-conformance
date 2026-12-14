## Paremetrized verification tests

Each subdirectory is used to parametrize test_verify():
* Name of the directory is the parametrized part of test name
* Name should end in "_fail" if the verification is expected to fail
* Directory must contain
  * `bundle.sigstore.json`: The signature bundle
  * `README`: Explanation of the test: why it should fail/succeed
* Directory may optionally contain
  * `artifact`: The signed artifact. For DSSE (in-toto) envelopes, this file represents the subject of the attestation. (If not provided, "a.txt" from the parent directory is used)
  * `identity`: file contents are the signing identity (if not provided, "https://github.com/sigstore-conformance/extremely-dangerous-public-oidc-beacon/.github/workflows/extremely-dangerous-oidc-beacon.yml@refs/heads/main" is used)
  * `issuer`: file contents are the signing identity issuer (if not provided, "https://token.actions.githubusercontent.com" is used)
  * `key.pub`: The PEM-encoded public key used for verification. When this file is present, verification will be attempted with the key instead of OIDC
  * `trusted_root.json`: a custom trusted root (if one is not provided,
    the Sigstore public good production instance is used)

### Rekor v2 managed-key fixtures

The five `rekor2-managed-key-*` bundles share one offline test log. To recreate it:

1. Sign `a.txt` with fresh keys, in leaf order: ECDSA P-521 with SHA-512,
   RSA PKCS#1 v1.5 with SHA-256 (2048, 3072, 4096 bits), then Ed25519ph
   (OpenSSL `pkeyutl -sign -rawin -pkeyopt instance:Ed25519ph`).
2. For each signature, encode a canonical `hashedrekord` v0.0.2 entry using
   the artifact digest, signature, DER SubjectPublicKeyInfo and `keyDetails`.
   Use the SHA-256 of the DER key as the bundle's public key hint.
3. Build the SHA-256 Merkle tree over those five entries and include each
   leaf's proof. Sign the size-5 checkpoint for `rekor.example.org` with a
   separate Ed25519 log key. Use the same signed checkpoint and trusted root
   in all five fixtures. No Fulcio certificate or timestamp is involved.
