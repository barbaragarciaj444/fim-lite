# Security Policy

## Supported Versions

Security updates and bug fixes are maintained for the current `1.x` release series:

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

If you identify a bug in hash calculation, symlink traversal handling, or manifest parsing:

1. **Do not** disclose sensitive details in public GitHub Issues.
2. Submit a private report via the **Security → Advisories** tab on GitHub.
3. Include your operating system, Python/PowerShell version, and clear reproduction steps.

You will receive an initial response within **48 hours**.

## Integrity & Safety Notice

`fim-lite` operates strictly in read-only mode. Store generated baseline manifests on read-only media or an external system to prevent unauthorized tampering.
