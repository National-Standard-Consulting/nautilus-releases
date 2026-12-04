# Known issues

This page describes the most recent published build, v0.3.0-beta.1. Entries are removed when fixed.

## 1. A fresh install runs on a reduced embedding model

The first-run wizard references a model file the installer does not place on disk, so new installs fall back to a smaller bundled model. The program works; retrieval quality is below target. Fixed for the next build.

## 2. Installing over a 0.2.x build skips the first-run wizard

If the machine previously ran an older Nautilus, the first-run wizard does not appear and new model settings are left unset.

**Workaround:** uninstall Nautilus, delete `%LOCALAPPDATA%\Nautilus\nautilus_config.json`, then reinstall. Fixed for the next build.

## 3. Declining the consent dialog leaves the vault empty

Optional starter content is offered once, at first launch. Declining cannot be undone from the interface yet. You can still ingest your own documents. A way to change this choice later is planned.

## 4. Beta builds are not code-signed

Windows will show a SmartScreen warning on every download until signed releases ship. Always verify the SHA-256 checksum before running a download, as described in the [install guide](INSTALL.md).

## Not an issue, but changed from 0.2.x

The cloud gateway (Echelon) is not included in this build. All AI processing is local. Cloud-assisted mode returns in a later beta; its data handling will be documented here, and in the consent flow, before it ships.

If your problem is not listed here, report it: [report form](https://nautilus-beta-feedback.chrisyoung8456.workers.dev).
