# Security Policy

This repository (`gina-crm`) hosts only the static HTML and CSS consultancy showcase and brand study, with **zero JavaScript, zero forms, zero cookies, and zero customer data**.

Every static page enforces a `Content-Security-Policy` meta policy with `script-src 'none'` and `object-src 'none'`, plus `referrer` policy `strict-origin-when-cross-origin`. All visual case-study plates use 100% synthetic data.

## Official Channels & Companion Repositories

To verify authenticity and avoid brand impersonation:
- **Official site:** `https://isaacantunesfacha-dev.github.io/gina-crm/`
- **Brand & methodology showcase:** [`isaacantunesfacha-dev/gina-crm`](https://github.com/isaacantunesfacha-dev/gina-crm)
- **Chapter 1 — Lifecycle CRM & Agentforce lab:** [`isaacantunesfacha-dev/gina-training-lab`](https://github.com/isaacantunesfacha-dev/gina-training-lab/blob/main/docs/seguranca.md)
- **Chapter 2 — Fail-closed CRM retrieval & governance gate:** [`isaacantunesfacha-dev/need-to-know`](https://github.com/isaacantunesfacha-dev/need-to-know/blob/main/SECURITY.md)

Gina never requests CRM credentials, API keys, or unsolicited payments outside an agreed engagement.

## Reporting a Vulnerability

Please report security issues privately via GitHub: **Security → Report a vulnerability**. Reports submitted through this channel are visible only to the repository maintainer.

Do not open public GitHub issues for security reports.

Examples of in-scope reports for this repository:
- A static page loading resources from an unexpected or untrusted origin;
- A broken or hijacked external link;
- Any accidental inclusion of personal identifiers or credentials.
