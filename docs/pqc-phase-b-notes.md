# Phase B (authentication / signatures) — stackstonewine notes

Companion to Phase A (`docs/pqc-phase-a-notes.md`). Focus: migrate **authenticity** toward ML-DSA after hybrid KEX. No hand-rolled crypto.

**Allowed authenticity algorithms:** ML-DSA (target); **RSA-3072** or **NIST P-384** only as documented stopgaps where peers lack ML-DSA.

## Live baseline (re-check after renewals)

| Item | Last observed (2026-12-05) | Target |
|---|---|---|
| `https://stackstonewine.vercel.app` leaf | **RSA-2048** `CN=*.vercel.app` (GTS WR1) | ML-DSA; stopgap **P-384** (or RSA-3072) |
| Intermediates / roots | Classical RSA (GTS WR1 2048 / GTS Root R1 4096) | Follow CA + Vercel rollouts |
| TLS KEX | Hybrid `X25519MLKEM768` for modern browsers (Phase A) | Keep classical fallback until telemetry says otherwise |

Probe leaf algorithm:

```bash
echo | openssl s_client -connect stackstonewine.vercel.app:443 \
  -servername stackstonewine.vercel.app 2>/dev/null \
  | openssl x509 -noout -text | grep -E 'Public Key Algorithm|Public-Key:|NIST CURVE'
```

## What this repo can change

| Change | In-repo? | Status |
|---|---|---|
| Document Phase B policy + tracking | Yes | This file |
| Choose leaf / CA algorithms for `*.vercel.app` | **No** | Vercel-managed certificates |
| Upload custom SSL (P-384 / RSA-3072) | **No** (app repo) | Enterprise dashboard/CLI only; not auto-renewed |
| Mint DIY ML-DSA / self-signed PEMs | **Forbidden** | Never hand-roll or invent fake PQ certs |
| SSH host/user key migration | **No** | Operator `~/.ssh` + forge peers |
| Code / artifact signing | Only when CI/releases appear | Prefer ML-DSA via established tools (e.g. sigstore/cosign); stopgaps RSA-3072 / P-384 |

## Platform facts (leaf / CA)

Vercel documents:

- Managed certs are **RSA-2048** today (NSA-acceptable interim).
- Move to **ECDSA P-384** as certificates **renew**, with **no customer action**.
- Publicly trusted post-quantum certificates are not broadly available yet; broader availability expected **2027**. Vercel will roll them out automatically when CAs and browsers support them.

Let’s Encrypt (typical ACME issuer for Vercel custom domains) aims for **ML-DSA Merkle Tree Certificates** around early **February 2027** (target, depends on root programs / browsers). LE already supports end-entity **ECDSA P-384** and **RSA-3072** when the ACME client requests them — Vercel’s managed ACME client chooses the key type, not this static HTML repo.

**Custom SSL upload** (`vercel certs add`) is **Enterprise-only**, prioritizes over managed certs, and **does not auto-renew**. Do not pursue for `*.vercel.app` unless Enterprise + a clear stopgap need that managed P-384 cannot meet.

Sources:

- https://vercel.com/blog/vercels-response-to-the-nsa-guidance-on-post-quantum-cryptography
- https://vercel.com/docs/cdn-security/encryption
- https://vercel.com/docs/domains/custom-ssl-certificate
- https://letsencrypt.org/2026/12/03/crypto-algorithms.html

## Algorithm policy (future backend / signing)

If this project later adds auth, APIs, CI signing, or mTLS, the introducing PR **must** document algorithm choice against this list:

| Use | Prefer | Stopgap only | Avoid |
|---|---|---|---|
| TLS server certs | ML-DSA (when publicly trusted) | P-384, RSA-3072 | RSA-2048, P-256 alone as long-term choice |
| Code / release signing | ML-DSA via vendor tools | P-384 / RSA-3072 in established signers | Custom signature schemes, ad-hoc WebCrypto |
| JWT / JWS | ML-DSA (or platform PQ OIDC) | Documented stopgaps | Classical-only weak defaults without review |
| SSH user keys | ML-DSA hybrid when peer accepts | Ed25519 today; P-384 / RSA-3072 if policy demands stronger classical | Uploading unsupported ML-DSA keys that break forge auth |

## SSH (ops only — no in-repo config)

There is no `sshd_config` or committed `~/.ssh` in this tree.

1. Prefer PQ **KEX** with a modern OpenSSH client (`mlkem768x25519-sha256` / `sntrup761x25519-sha512`) — GitHub already negotiates hybrid KEX.
2. Keep classical **user** keys (Ed25519, or stopgap P-384 / RSA-3072) until the forge advertises ML-DSA in `server-sig-algs`.
3. Do not invent forge-side host-key configs here.

```sshconfig
Host github.com
  HostName github.com
  User git
  # Prefer hybrid KEX when local OpenSSH supports it (OpenSSH ≥ 9.9 / 10.x).
  KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com,curve25519-sha256
```

Verify:

```bash
ssh -vT git@github.com 2>&1 | grep 'kex: algorithm'
```

## Explicit non-goals

- No WebCrypto / JS crypto polyfills for “PQ auth”
- No ACME clients, cert PEMs, or private keys in this repository
- No Enterprise custom-cert chase solely to swap RSA-2048 → RSA-3072 if managed P-384 is imminent
- No forcing classical TLS group removal on Vercel

## Recommended ops follow-ups

1. After the next managed cert renew (~Jan 2027 for current `*.vercel.app` leaf), re-run the leaf probe and confirm **P-384** (or document if still RSA-2048).
2. Optional: enroll in Vercel’s P-384 CDN experiment if a faster leaf migration is needed before natural renew.
3. Maintainers: upgrade OpenSSH; inventory personal SSH keys; wait for GitHub ML-DSA user-key support before rotating auth keys to ML-DSA.
