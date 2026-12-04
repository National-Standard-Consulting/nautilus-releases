<img src="assets/nautilus_lockup.png" width="420" alt="Nautilus">

# Nautilus releases

Releases and documentation for Nautilus, a memory system for AI. Published by [National Standard Consulting](https://nationalstandardconsulting.com).

This repository holds release artifacts only. Installers and checksums are on the [Releases page](https://github.com/National-Standard-Consulting/nautilus-releases/releases). Source code is not published here.

## What Nautilus does

- Ingests your documents, notes, and reference material into a local memory vault
- Carries knowledge across sessions instead of starting from zero each time
- Records the source of every stored fact, so an answer can be traced to where it came from
- Checks claims against stored evidence before presenting them

Everything runs on your machine. See [Privacy](docs/PRIVACY.md) for the full statement.

## Current release

| | |
|---|---|
| Version | [v0.3.0-beta.1](https://github.com/National-Standard-Consulting/nautilus-releases/releases/tag/v0.3.0-beta.1) |
| Platform | Windows 10 / 11, 64-bit |
| Installer | ~1.4 GB, per-user install, no admin rights required |
| Status | Private beta, free during the program |

**Start here:** [Install guide](docs/INSTALL.md)  
**Before reporting a problem:** [Known issues](docs/KNOWN_ISSUES.md)  
**How data is handled:** [Privacy](docs/PRIVACY.md)

Verify any download before running it:

```
certutil -hashfile Nautilus_v0.3.0-beta.1_setup.exe SHA256
```

The output must match `SHA256SUMS` in the same release. If it does not, do not run the file and contact us through the report form.

## Reporting an issue

Use the [report form](https://nautilus-beta-feedback.chrisyoung8456.workers.dev). Include:

1. What happened
2. What you expected to happen
3. Where you were in the app

An email address is optional; include one if you want a reply. If we need logs, they are at `%LOCALAPPDATA%\Nautilus\local_workspace\vault\memory\`, and you choose what to send. No diagnostic data leaves your machine on its own.

## How the beta runs

- New builds are published on Tuesdays, or we state why there is no build
- Every release page carries its own notes and checksums
- [Known issues](docs/KNOWN_ISSUES.md) always describes the most recent build

National Standard Consulting
