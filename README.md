# f5-upgrade — Zero-Touch TMOS Upgrade Automation

> **Live site:** https://lipford-dutch.github.io/f5-upgrade-site/

Landing page for **f5-upgrade**, an engineering project that makes F5 BIG-IP
(TMOS) firmware upgrades **unattended, resumable, and HA-safe**.

## Why it exists

Upgrading a BIG-IP fleet is high-stakes and full of ways to fail: reboots that
hang, HA pairs upgraded in the wrong order, credentials leaking into process
tables, and runs that can't recover when the network blinks mid-window. This
project removes those failure modes.

## Highlights

- **Durable resume engine** — state persists after every step; kill it mid-upgrade
  and it resumes exactly where it left off.
- **HA-safe sequencing** — standby-first ordering with a runtime guard against
  touching the active node out of turn.
- **Authenticated secrets** — Fernet (AES-128-CBC + HMAC) with PBKDF2 key
  derivation; never plaintext, never on a command line.
- **Secure transport** — pure-Python SSH/SFTP, no `shell=True`, strict host keys.
- **Declarative orchestration** — idempotent Ansible roles wrap a tested Python
  library; one source of truth, not logic copied into YAML.
- **Source-of-Truth ready** — designed to consume intent from Nautobot (dynamic
  inventory, GraphQL, write-back of observed state).

## About this repository

This repo hosts the **public landing page only** (static HTML/CSS/JS for GitHub
Pages). The implementation lives in a private engineering repository; reach out
for access or a walkthrough.

## Local preview

```bash
git clone https://github.com/Lipford-Dutch/f5-upgrade-site.git
cd f5-upgrade-site
python -m http.server 8080   # → http://localhost:8080
```

---

<sub>Not affiliated with or endorsed by F5, Inc. “BIG-IP” and “TMOS” are trademarks of F5, Inc.</sub>
