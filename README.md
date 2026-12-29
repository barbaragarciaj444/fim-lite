<div align="right">

[![Windows](https://shields.io)](https://github.com/barbaragarciaj444/fim-lite/releases/download/v1.0.0/fim-lite-setup.msi)
[![PowerShell](https://shields.io)](https://github.com/barbaragarciaj444/fim-lite/releases/download/v1.0.0/fim-lite.ps1)
[![License](https://shields.io)](LICENSE)

</div>

# 📂 fim-lite

**Zero-dependency File Integrity Monitoring (FIM) utility for critical configuration directories and web roots.**

`fim-lite` builds deterministic SHA-256 manifests of important directories (`/etc`, web application roots, binary folders, or deployment artifacts) and detects unauthorized modifications, newly dropped files, permission changes, or missing files without requiring heavy background agents.

---

### Architecture & Data Flow

```text
  [ Target Directory ]
           │
           ▼
  ┌─────────────────┐      ┌──────────────────────┐
  │  fim-lite init  │ ───► │  manifest.sha256.json │  (Clean Baseline)
  └─────────────────┘      └──────────────────────┘
                                      │
                                      ▼
  ┌─────────────────┐      ┌──────────────────────┐
  │ fim-lite verify │ ◄─── │   Live File System   │
  └─────────────────┘      └──────────────────────┘
           │
           ▼
  [ NEW / MODIFIED / DELETED / PERMS CHANGED ]
```

---

### Common Use Cases & Commands

| Scenario | Command |
| :--- | :--- |
| **Create initial baseline** for a directory | `python3 fim_lite.py init /etc/nginx --out nginx.json` |
| **Verify live files** against saved baseline | `python3 fim_lite.py verify /etc/nginx --manifest nginx.json` |
| **Ignore temporary/log files** during scan | `python3 fim_lite.py verify /var/www --manifest www.json --exclude "*.log,*.tmp"` |
| **Run on Windows** via PowerShell script | `.\fim-lite.ps1 -Mode Verify -Path C:\inetpub\wwwroot -Manifest .\web.json` |

---

### Optional Configuration (`fim-config.json`)

For scheduled checks via Cron or Task Scheduler, you can store paths and exclusions in a single JSON file:

```json
{
  "watch_paths": [
    "/etc/ssh",
    "/etc/nginx/conf.d"
  ],
  "exclude_patterns": [
    "*.swp",
    "*.bak",
    "__pycache__"
  ],
  "algorithm": "sha256"
}
```

---

### Security & Governance

- **Read-Only Guarantee:** `fim-lite` only hashes and reads file metadata (`stat`). It never alters, quarantines, or deletes files on disk.
- **Vulnerability Disclosure:** Please review [SECURITY.md](SECURITY.md) before reporting issues.
- **License:** Released under the [MIT License](LICENSE).
