# Labby for TerraMaster TOS

Offline-prepared dual-architecture materials for `linux/amd64` and `linux/arm64`.

- Upstream: https://github.com/samuelloranger/labby
- Image: `ghcr.io/samuelloranger/labby:1.13.0`
- Container port: 8080
- Real NAS evidence: `C:\Users\guan\Documents\TOS应用上架\publish\extra100-labby-runtime-20261203.json`
- Submission status: offline_only_not_submitted
- ARM64 runtime evidence: `publish/extra100-labby-runtime-arm64-20261204-fixed.json`
- ARM64 screenshot: `precheck-screenshots/extra100/labby/arm64/runtime-fixed.png`
- The ARM fixture pre-created `/app/config` with uid 999 ownership so SQLite could initialize. An install-time ownership strategy is still required before official submission.
- App IDs: `labby-extra-tnas`, `labby-extra-tnas-arm64`
- Package version: `1.0.1`
