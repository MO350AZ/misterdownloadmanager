### Added

- **FileKeeper (`filekeeper.net`) direct link resolver** ([#TBD](https://github.com/anefzaoui/misterdownloadmanager/issues/TBD)):
  resolves public `filekeeper.net/<code >[/<name>]` links by reading the `/download?f=...`
  countdown element, waiting the bounded server-side countdown, posting `op=download2`, and
  following the redirect to the file server without replaying FileKeeper cookies onto `fetchio.cc`.
  Pages requiring a captcha or password are refused as needing the browser.

Rulebook: feature-builder
Verified: cargo fmt --all -- --check; cargo clippy --workspace --all-targets -- -D warnings; cargo test --workspace (Windows x64 via GitHub Actions); live download of a 2 GB FileKeeper link on Windows 11.
Not verified: FileKeeper links that present a captcha or password in production (covered by unit and labserver integration tests only).
Screenshots: none (engine-only site resolver; no UI changes).
AI disclosure: This code and its tests were written with AI assistance.
