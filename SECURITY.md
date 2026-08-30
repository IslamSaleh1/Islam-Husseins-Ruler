# Security Policy

## Reporting a vulnerability

Do not publish activation bypasses, customer information, portal credentials, signing material, or exploitable details in a public issue. Contact Islam Hussein privately through the activation portal or Discord and include the affected version plus clear reproduction steps.

## Release trust

- Download only from the official GitHub Releases page linked from the ruler.
- Every installer release should include a SHA-256 checksum and a Windows code-signing signature.
- Never commit `.env` files, API keys, databases, customer exports, certificates, or private source archives.
- GitHub Actions should receive secrets only through encrypted repository secrets with least privilege.

Supported versions will be listed in `version.json` once public releases begin.
