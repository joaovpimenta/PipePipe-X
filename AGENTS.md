# PipePipe-X

This repository pins other projects. Start with `.gitmodules` and `git submodule status --recursive` to distinguish changes in the parent from changes in `client`, `extractor` or `shared`.

The CI reference is `.github/workflows/ci.yml`. It checks out submodules recursively and builds the nightly app from `client/android` using JDK 24. Resolving the pinned commits, building the APK and running it on a device are separate checks.

**Blast radius and rollback** — a single pointer update can change media handling or the Android client. Compare the old and new submodule revisions and exercise the same local sample in each build. To reproduce an earlier build, restore the parent revision and its matching submodule commits together.
