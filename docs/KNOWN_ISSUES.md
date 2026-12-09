# Known issues

This page describes the most recent published build, v0.3.0-beta.2. Entries are removed when fixed.

## 1. The Wilson hallucination-check dataset does not ship on fresh installs

The public copy of the dataset changed after this build pinned its checksum. The installer notices the mismatch and installs nothing unverified, so new installs start without the hallucination-pattern dataset. Wilson itself works; its coverage of known hallucination patterns is reduced until the pin is refreshed in a coming build.

## 2. Installing over a 0.2.x build skips the first-run wizard

If the machine previously ran an older Nautilus, the first-run wizard does not appear and new model settings are left unset.

**Workaround:** uninstall Nautilus, delete `%LOCALAPPDATA%\Nautilus\nautilus_config.json`, then reinstall.

## 3. Declining the consent dialog leaves the vault empty

Optional starter content is offered once, at first launch. Declining cannot be undone from the interface yet. You can still ingest your own documents. A way to change this choice later is planned.

## 4. Beta builds are not code-signed

Windows will show a SmartScreen warning on every download until signed releases ship. Always verify the SHA-256 checksum before running a download, as described in the [install guide](INSTALL.md).

## Not an issue, but changed from 0.2.x

- The cloud gateway (Echelon) now ships with the installer and starts after install. Its data handling is documented in the consent flow.
- The installer accepts `/CONSENT=yes` on the command line for unattended installs; interactive installs still see the consent dialog.
- Fixed since beta.1: a fresh install no longer runs on a reduced embedding model - setup now launches the bundled embedder and fails the install if it cannot start.
- The installer is about 500 MB smaller: beta.1 packed the embedding model twice by mistake.

If your problem is not listed here, report it: [report form](https://nautilus-beta-feedback.chrisyoung8456.workers.dev).
