# Phase A (key exchange) — stackstonewine notes

Companion to the readiness audit. Focus: confidentiality KEX first; no hand-rolled crypto.

## What this repo can change

| Change | In-repo? | Status |
|---|---|---|
| Self-host fonts + hero images on same origin | Yes | Done in PR (reduces Google Fonts / Unsplash classical TLS blast radius for page assets) |
| Configure TLS cipher/groups on Vercel | **No** | Platform-managed; not exposed in `vercel.json` / static HTML |
| Drop classical-only TLS fallbacks on the edge | **No** | Would break older clients; Vercel keeps classical negotiation for peers that cannot offer hybrid |
| SSH `mlkem768x25519-sha256` | **No** | No `.ssh` / deploy SSH config in tree — ops-only (see below) |
| Leaf cert RSA-2048 → P-384 / RSA-3072 / ML-DSA | **No** | Phase B / CA + Vercel roadmap; do not force unverified CA changes |

## Hosting TLS (Vercel) — platform facts

Vercel documents that deployments already offer TLS 1.3 hybrid KEX **`X25519MLKEM768`** for clients that advertise it (Chrome ≥ 131, Firefox ≥ 132, Safari ≥ 26). There is **no in-repo toggle** to enable, prefer, or require hybrid groups.

Sources:

- [Encryption and TLS](https://vercel.com/docs/cdn-security/encryption) — Post-quantum cryptography section
- [Changelog: Post-quantum crypto](https://vercel.com/changelog/post-quantum-crypto) (2025-11-07)
- [NSA guidance response](https://vercel.com/blog/vercels-response-to-the-nsa-guidance-on-post-quantum-cryptography) (2026-12-03)

**Why the audit saw classical X25519:** the audit environment used OpenSSL **3.0.13**, which cannot offer `X25519MLKEM768`. A classical-capable client will still negotiate classical X25519 against Vercel. That is expected fallback behavior — **do not remove it** from this static site without peer telemetry.

**Certificate (Phase B):** Vercel still issues **RSA-2048** leaves for `*.vercel.app` today; blog notes a move toward **ECDSA P-384** on renewal and automatic PQ certs when CAs/browsers support them. Not actionable from this repository.

**Ops check (maintainers):** validate hybrid negotiation with a PQ-capable client, e.g. recent Chrome DevTools Security panel, or OpenSSL ≥ 3.5:

```bash
openssl s_client -connect stackstonewine.vercel.app:443 \
  -servername stackstonewine.vercel.app \
  -groups X25519MLKEM768 </dev/null 2>&1 | grep -i 'Server Temp Key'
```

Expect `X25519MLKEM768` (or vendor-equivalent wording) when both sides support it.

## SSH / git (ops only — no in-repo config)

There is no `sshd_config`, Ansible, or client `~/.ssh/config` in this repository. Prefer hybrid KEX on operator machines once peers support it:

```sshconfig
Host github.com
  HostName github.com
  # Prefer hybrid KEX when local OpenSSH and GitHub both advertise it.
  KexAlgorithms mlkem768x25519-sha256,curve25519-sha256,zstd@libssh.org,ecdh-sha2-nistp256
```

Only enable `mlkem768x25519-sha256` after confirming local OpenSSH and GitHub advertise it (`ssh -G github.com` / release notes). Do not invent forge-side configs in this app repo. HTTPS remotes remain limited by GitHub’s TLS stack (separate peer).

## Same-origin asset migration (this PR)

Removed visitor dependencies on:

- `fonts.googleapis.com` / `fonts.gstatic.com` (observed classical X25519 + P-256)
- `images.unsplash.com` (observed classical X25519 + RSA-2048)

Assets now load from `/assets/...` on the deployment origin so their TLS rides the same Vercel handshake as the HTML. Licenses/attribution: `assets/ATTRIBUTIONS.md`.

`vercel.json` only adds `/` → `/Wine-index.html` rewrite and long-cache headers for `/assets/*` — **no TLS algorithm settings** (none exist).

## Explicit non-goals for this PR

- No WebCrypto / JS crypto polyfills
- No custom TLS terminator, ACME, or cert upload
- No forcing classical-group removal on Vercel
- No Phase B leaf/OIDC/signing changes
- No inventing SSH configs committed as if they were app config

## Recommended next PR

1. **Redeploy / verify** Vercel project (live `stackstonewine.vercel.app` returned `DEPLOYMENT_NOT_FOUND` during this work) and confirm hybrid KEX with a modern browser.
2. Optional small follow-up: rename entry to `index.html` if rewrite preference changes; still no crypto.
3. **Phase B ticket:** track Vercel leaf migration to P-384 / RSA-3072 stopgap then ML-DSA when CA ecosystem allows — still platform-driven.
