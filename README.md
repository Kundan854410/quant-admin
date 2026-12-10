# QuantAdmin

**QuantAdmin** is Quantrinity's **ADR-020 Zero-Trust Operations Control Plane**, hosted exclusively on the isolated operations origin [`ops.quantrinity.in`](https://ops.quantrinity.in) (with `admin.quantrinity.in` as secondary ops alias).

QuantAdmin is a fork of [`refinedev/refine`](https://github.com/refinedev/refine) (MIT). All core `@refinedev/*` workspace packages and upstream examples (including `examples/finefoods-antd/`) remain intact as the underlying headless React/TypeScript admin framework.

## Architecture & ADR-020 Zero-Trust Security Model

### 1. Isolated Ops Host (`ops.quantrinity.in`)
- **Strict Host Allowlist:** QuantAdmin serves only authenticated Zero-Trust operations hosts (`OPS_ALLOWED_HOSTS=ops.quantrinity.in`). Consumer hosts never expose `/admin` or `/ops` routes and fail closed with HTTP `404`.
- **Hardened Security Headers:** Every response (including `404` responses) enforces:
  - `X-Robots-Tag: noindex, nofollow`
  - `X-Frame-Options: DENY`
  - `Referrer-Policy: no-referrer`
- **Edge & Session Isolation:** Protected by Cloudflare Zero Trust Access and QuantID OIDC (`https://id.quantmail.in/oidc`), binding dedicated staff sessions (`__Host-quant.admin`, `HttpOnly; Secure; SameSite=Strict`).

### 2. Five Deny-by-Default RBAC Roles
Access is governed by an explicit server-side capability matrix across five department roles:

| Role | Scope |
| --- | --- |
| `super_admin` | Full control plane access, operator onboarding/offboarding, kill-switch execution, and plugin registry management |
| `l2_trust_safety` | Case triage/enforcement, account inspect/suspend/ban/unban, verification decisions, Four-Eyes approvals, audit log reads, API key revocation |
| `l1_moderator` | Case read/assign, account read/suspend, plugin read, approval read |
| `verification_ops` | Case read, account read/inspect, verification approve/reject, Four-Eyes approvals, plugin read |
| `support_agent` | Case read/assign, account read, plugin read |

### 3. Four-Eyes Dual Approval
High-impact mutations (such as `case.enforce`, `account.inspect_pii`, `account.suspend`, `account.ban`, `verification.approve`, `verification.reject`, and `api_key.revoke`) return `202 pending_approval` and require a second, distinct authorized operator to approve before execution:
- Self-approval is strictly rejected (`403 self_approval_forbidden`).
- Audit records capture both `requestedBy` and `approvedBy` identities alongside ticket justification.

### 4. 0ms Offboard Kill-Switch
Offboarding an operator synchronously increments `tokenVersion` and purges all active staff sessions, invalidating compromised or departing operator credentials in **0ms** without waiting for token expiry.

### 5. Per-Product Plugin Modules
QuantAdmin organizes ecosystem operations into isolated per-product plugin modules plugged into the shared `@refinedev/core` data/auth/access-control abstractions:
- **Connectors & Integrations:** Product service connectors and webhook health controls.
- **AI Gateway Tiers:** Quanti AI (`/v1`) tier policies, quota management, and safety overrides.
- **API Keys & Credentials:** Scoped service key issuance, rotation, and Four-Eyes revocation.
- **Trust & Safety:** Cross-product moderation queues, PII-masked account inspection, and verification workflows.

## Repository Layout

| Path | Purpose |
| --- | --- |
| `packages/` | Core `@refinedev/*` workspace packages (preserved intact) |
| `examples/finefoods-antd/` | Upstream Refine + Ant Design reference app template |
| `REPO_MANIFEST.json` | Quantrinity ecosystem manifest (`ports.web: 3026`, ADR-020 ops metadata, upstream provenance) |
| `.env.quantrinity.example` | QuantID OIDC and ADR-020 host-isolation environment template |
| `.github/workflows/quant-ci.yml` | Quantrinity governance, manifest, JSON, and whitespace CI checks |
| `LICENSE` | Upstream MIT License (`Copyright (c) 2022 Refine Development Inc.`) |
| `NOTICES.txt` | Third-party attribution and summary of Quantrinity modifications |

## Local Development & Configuration

- **Assigned Web Port:** `3026` (see `REPO_MANIFEST.json`)
- **Runtime:** Node.js >= 18, pnpm >= 9 (`pnpm@9.4.0`)

Copy `.env.quantrinity.example` to `.env` and configure secrets via your secret manager:

| Variable | Description | Default |
| --- | --- | --- |
| `OPS_ALLOWED_HOSTS` | Strict host allowlist for ADR-020 ops isolation | `ops.quantrinity.in` |
| `QUANTID_ISSUER` | QuantID OIDC issuer URL | `https://id.quantmail.in/oidc` |
| `PORT` / `QUANTADMIN_WEB_PORT` | Local web control plane port | `3026` |

## Validation

Quantrinity governance CI (`.github/workflows/quant-ci.yml`) validates:
- Presence of `LICENSE`, `NOTICES.txt`, `README.md`, `REPO_MANIFEST.json`, and `.env.quantrinity.example`
- Preservation of upstream `refinedev/refine` MIT attribution
- JSON validity and `REPO_MANIFEST.json` contract (`ports.web === 3026`, ADR-020 metadata)
- Clean git diff whitespace (`git diff --check`)

## License & Attribution

QuantAdmin is licensed under the **MIT License**. The original [`LICENSE`](./LICENSE) (`Copyright (c) 2022 Refine Development Inc.`) is preserved unchanged, and [`NOTICES.txt`](./NOTICES.txt) records upstream attribution for `refinedev/refine`.

QuantAdmin is not affiliated with or endorsed by Refine Development Inc.
