# Release Checklist

1. Build from the private, clean source repository.
2. Run syntax, persistence, portal, resolution, and live in-game regression tests.
3. Sign the Windows executable with the release certificate.
4. Generate and record the installer SHA-256 checksum.
5. Update `version.json`, set `published` to `true`, and add concise release notes.
6. Create a GitHub Release and attach only the signed installer and checksum.
7. Confirm the ruler's **Check for Updates** action opens the new release.
8. Verify the previous version still reports the update and the new version reports latest.
9. Never upload source archives, secrets, activation databases, or signing keys.
