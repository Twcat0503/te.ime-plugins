# Changelog

Changes to the te.ime official plugin catalog. Each push to `main` is live for every user, so entries are dated rather than versioned.

## 2026-12-25

- Update `sync` to te-sync 0.1.0-beta.13 from the te.ime v0.1.0-beta.13 release. A device that joins a group keeps the custom words its user wrote and merges them with the group's, a connection reset by a hub over `http://` is tried once more, and the Windows program no longer needs the Visual C++ Redistributable. On the command line, `te-sync setup` refuses to replace an existing setup without `--replace`. The format of the synced files is unchanged, so devices can be updated one at a time.
- SHA-256 values come from the release's `SHA256SUMS` and match the asset digests. `dev-terms` and `example-pack` stay on their files: the ones attached to beta.13 have the same version and words, and differ only in `NOTICE`.

## 2026-12-22

- Update `sync` to te-sync 0.1.0-beta.10 from the te.ime v0.1.0-beta.10 release. It says what to check when the hub cannot be reached, tells an address that is no hub apart without sending the key, and starts automatic sync on Windows as soon as it is turned on. The README links the guide to hosting a hub.
- List `dev-terms` 1.0.0, 36 developer abbreviations with digits such as `GPT4` and `k8s`, from the same release. te.ime before 0.1.0-beta.10 installs it but skips these words. The catalog cannot ask for a pre-release version, so the description says so.
- SHA-256 values come from the release's `SHA256SUMS` and match the asset digests. `example-pack` stays on the v0.1.0-beta.7 file, which is identical to the one attached to beta.10.
- `scripts/catalog.py check` accepts English words made of letters and digits in data packs, as te.ime does since ADR-0047.

## 2026-12-18

- Update `sync` to te-sync 0.1.0-beta.8 from the te.ime v0.1.0-beta.8 release. It fixes automatic sync on Windows, which could not be turned on without administrator rights. SHA-256 values come from the release's `SHA256SUMS` and match the asset digests. `example-pack` stays on the v0.1.0-beta.7 file, which is identical to the one attached to beta.8.
- Match the `sync` description to the plugin's own `plugin.ini`, and use the plugin kind names of the te.ime interface (「資料包」, 「程式」) in the README.

## 2026-12-17

- List `sync` (te-sync 0.1.0-beta.7 for windows-x64, linux-x64 and macos-arm64) and `example-pack` 1.0.0, from the te.ime v0.1.0-beta.7 release. SHA-256 values come from the release's `SHA256SUMS` and match the asset digests.
- Publish the catalog with no plugins yet, so the official catalog address answers with an empty list instead of HTTP 404. `te-sync` and the example data pack will be listed once a te.ime release attaches their `.zip` files.
- Add `scripts/catalog.py` (`build`, `check`) and a CI workflow that checks the descriptors, `catalog.ini` with `te-plugin validate-catalog`, and every listed archive (size, SHA-256, paths, contents), on push, on pull requests and weekly.
