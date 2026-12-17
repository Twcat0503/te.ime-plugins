# Changelog

Changes to the te.ime official plugin catalog. Each push to `main` is live for every user, so entries are dated rather than versioned.

## 2026-12-17

- List `sync` (te-sync 0.1.0-beta.7 for windows-x64, linux-x64 and macos-arm64) and `example-pack` 1.0.0, from the te.ime v0.1.0-beta.7 release. SHA-256 values come from the release's `SHA256SUMS` and match the asset digests.
- Publish the catalog with no plugins yet, so the official catalog address answers with an empty list instead of HTTP 404. `te-sync` and the example data pack will be listed once a te.ime release attaches their `.zip` files.
- Add `scripts/catalog.py` (`build`, `check`) and a CI workflow that checks the descriptors, `catalog.ini` with `te-plugin validate-catalog`, and every listed archive (size, SHA-256, paths, contents), on push, on pull requests and weekly.
