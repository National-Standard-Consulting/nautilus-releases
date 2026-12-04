![Nautilus](assets/hero_infographic.png)

# Nautilus releases

**Nautilus is a system of record for your work.** Package your knowledge once: documents, notes, decisions, reference material. Get credible output back: answers that carry their source, their date, and the evidence check behind them, every session, on your own machine.

Published by [National Standard Consulting](https://nationalstandardconsulting.com). This repository holds release artifacts only; installers and checksums live on the [Releases page](https://github.com/National-Standard-Consulting/nautilus-releases/releases). Source code is not published here.

## Why this is different from an AI memory add-on

Memory plugins make a model recall more. Nautilus makes what it recalls **accountable**:

- Every stored fact keeps its provenance: source file, location, ingest date
- Claims are checked against stored evidence before they are presented
- The record is a tamper-evident hash chain, so the system of record stays trustworthy

That is what makes packaged knowledge something you can stake work on, instead of something you re-verify by hand. Everything runs on your machine; see [Privacy](docs/PRIVACY.md).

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
