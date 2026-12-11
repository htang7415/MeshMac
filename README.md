# MeshMac

Ultra-lightweight native macOS menu bar utility that keeps your Mac healthy through autonomous, conservative resource maintenance: Trash, Xcode and Simulator leftovers, package-manager and AI-tool caches, Docker builder cache and more.

> **Status: dry-run.** The current releases only *observe and report* what could be reclaimed. Nothing is deleted. Real cleanup will be enabled per integration after a validated dry-run period.

## Principles
- **Safe by construction:** no authorization evidence, or any uncertainty about ownership, idleness or reclaimability, means skip. User data, source code, worktrees, credentials, sessions, databases, model weights, Docker volumes and Simulator data are never touched.
- **No sudo, no force-kill, no reboot.**
- **Tiny footprint:** idle CPU ≈ 0%, memory under 30 MB, app under 10 MB, history under 5 MB. These limits are enforced in CI on every change.
- **Local only:** no network access, no telemetry.

## Install
Download `MeshMac-<version>.dmg` from [Releases](https://github.com/htang7415/MeshMac/releases), drag MeshMac to Applications. Releases are signed with a Developer ID and notarized by Apple. Requires macOS 14 or later.

A command-line helper ships inside the app: `MeshMac.app/Contents/Helpers/meshmac status [--json]` and `meshmac run` (one dry-run pass).

## Links
[Changelog](CHANGELOG.md) · [Security policy](SECURITY.md) · [Report an issue](https://github.com/htang7415/MeshMac/issues/new/choose)
