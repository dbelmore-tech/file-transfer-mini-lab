# File Transfer Mini-Lab (FTP & SFTP)

A small, practical lab demonstrating how to stand up **local file transfer services** quickly and safely for testing, development, and home-lab use.

This project covers:
- A **one-command Python FTP server** (LAN-only, for quick testing)
- A **secure SFTP alternative** using built-in OpenSSH
- Basic security considerations and troubleshooting notes

---

## Why this exists

Sometimes you just need to:
- Move files between machines on a local network
- Validate firewall or client behavior
- Test scripts, automations, or integrations
- Reconfirm how *simple* local services can be

This repo documents the **minimum viable setup**, not an over-engineered solution.

---

## Quickstart: Python FTP Server (LAN-only)

> ⚠️ **Plain FTP is unencrypted.**  
> Use this only on a trusted local network.

### Prerequisites
- Python 3.9+
- `pip`

### Install dependency
```bash
pip install pyftpdlib
