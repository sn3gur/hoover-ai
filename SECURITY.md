# Security Policy

Hoover AI is a personal prototype and a curated public showcase. It is not
a production security product and has not been independently audited.
Security reports are still very welcome, especially for the guardrail modules.

## Supported Versions

Only the latest code on the `main` branch receives fixes.

| Version | Supported |
|---|---|
| `main` (latest) | ✅ |
| Older commits and tags | ❌ |

## In Scope

- `policy_engine.py`: bypassing default-deny, Class D/E approvals,
  Class F hard blocks, HMAC approval spoofing or replay, egress redaction
- `reply_filter.py`: code or commands reaching speech output, or
  system-change proposals slipping past the gate
- `vault_index.py`: private notes being indexed or read, or protected-note
  tampering going undetected
- Any personal data, credential, or local path accidentally committed

The `native/` files are reference code and are not executed in this
repository. Reports about them are welcome but lower priority.

## Reporting a Vulnerability

**Please do not open a public issue for security problems.**

Report privately through GitHub:
**Security tab → Report a vulnerability**
(https://github.com/sn3gur/hoover-ai/security/advisories/new)

Please include:
- which file and function are affected
- steps or a small input that reproduces the problem
- what you expected and what happened

## What to Expect

- An acknowledgement within **7 days**
- An assessment of whether the report is accepted within **14 days**
- If accepted: a fix on `main`, then a public advisory crediting you
  (unless you prefer to stay anonymous)
- If declined: a short explanation of why
