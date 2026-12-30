# CloudEngine-CI

CI trigger dashboard only. **No source code lives in this repository.**

The engine sources live in a private Gitea instance on the maintainer's
hardware. Hosted runners download the tree over an authenticated HTTPS tunnel
at build time; nothing is stored in this repo and the runner workspace is
ephemeral.

- Trigger: **Actions → remote-ci → Run workflow** (choose the CMake preset).
- Config: repo *variables* hold the tunnel URL (`GITEA_URL`); the *secret*
  `GITEA_CI_TOKEN` is a read-only Gitea token.
- The local tree still runs everything offline: `scripts/package-sdk.sh`,
  `scripts/test-sdk-consumer.sh`, and the presets in `CMakePresets.json`.
